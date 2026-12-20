# Locators

## What it is

A locator is Playwright's lazy way to find an element when an action or assertion runs.
It is not a stored WebElement. It re-resolves against the current DOM, which helps when
modern apps re-render.

## Why it matters

Locator strategy decides whether a test suite survives UI change. Interviewers check if
you know semantic locators, strict mode, filters, test ids, CSS/XPath fallback, and the
accessibility connection.

- **Weak answer:** "I use CSS or XPath copied from DevTools."
- **Strong SDET answer adds:** the priority order, scoping for repeated rows, strict mode as a feature, and the accessibility link.

## Topic breakdown

### How it works, in plain words

A locator is not a saved element; it is a recipe for finding one. Every time you click, fill or assert, Playwright runs the recipe again against the current page, waits until it matches, then acts. That is why there are no stale element errors: if the page re-renders, the next action simply finds the new element. A locator is also strict: if the recipe matches more than one element when you need one, Playwright stops with an error instead of guessing. The best recipes describe what a user sees (role plus name, label, text) because that survives markup changes; CSS and XPath describe the page's wiring, which changes more often.

### Main subtopics, terms and exact wording

| Priority | Locator | Use for |
|---|---|---|
| 1 | `getByRole` | Buttons, links, headings, checkboxes, dialogs |
| 2 | `getByLabel` | Form fields with labels |
| 3 | `getByPlaceholder` | Inputs without good labels |
| 4 | `getByText` | Visible non-interactive text |
| 5 | `getByAltText` | Images/areas with alt text |
| 6 | `getByTitle` | Elements with title attribute |
| 7 | `getByTestId` | Stable automation contract |
| 8 | `locator('css/xpath')` | Fallback/special DOM cases |

#### Core syntax

```typescript
page.getByRole('button', { name: 'Submit' });
page.getByLabel('Email');
page.getByPlaceholder('name@example.com');
page.getByText('Welcome');
page.getByAltText('Product image');
page.getByTitle('Close');
page.getByTestId('submit-button');
page.locator('button.primary');
page.locator('//button[text()="Submit"]');
```

**Does:** one line for each locator type. **You see:** nothing yet; locators are lazy and only run when you act or assert.

#### Filtering and chaining

```typescript
await page
  .getByRole('listitem')
  .filter({ hasText: 'Product 2' })
  .getByRole('button', { name: 'Add to cart' })
  .click();
```

**Does:** finds the product list item containing 'Product 2', then its 'Add to cart' button, and clicks it. **You see:** one click; strict mode fails if more than one item contains that text.

```typescript
await page
  .getByRole('row', { name: /Alex/ })
  .getByRole('button', { name: 'Edit' })
  .click();
```

**Does:** finds the table row whose name matches `/Alex/`, then its Edit button. **You see:** one click on that row's Edit button.

Advanced filters and operators:

```typescript
await page.getByRole('listitem').filter({ hasText: 'Product 2' });
await page.getByRole('listitem').filter({ hasNotText: 'Out of stock' });
await page.getByRole('listitem').filter({
  has: page.getByRole('heading', { name: 'Product 2' })
});
await page.getByRole('listitem').filter({
  hasNot: page.getByText('Archived')
});
```

**Does:** the four filters: contains text, does not contain text, has a child, has no child. **You see:** a narrower locator; no action until you use it.

```typescript
const subscribeButton = page
  .getByRole('button')
  .and(page.getByTitle('Subscribe'));

const newButton = page.getByRole('button', { name: 'New' });
const securityDialog = page.getByText('Confirm security settings');
await expect(newButton.or(securityDialog).first()).toBeVisible();
```

**Does:** `and` requires both conditions on one element; `or` accepts either state. **You see:** the assertion passes if either the New button or the security dialog is visible.

List and visibility handling:

```typescript
await expect(page.getByRole('listitem')).toHaveCount(3);
await expect(page.getByRole('listitem')).toHaveText(['apple', 'banana', 'orange']);
await page.getByRole('listitem').nth(1).click();
await page.locator('button').filter({ visible: true }).click();
```

**Does:** `toHaveCount` and `toHaveText([...])` assert a whole list; `nth(1)` clicks the second item; `filter({ visible: true })` ignores hidden matches. **You see:** a count or list mismatch fails after the 5 s assertion timeout [docs: test-assertions, test-timeouts].

Use `first()`, `last()`, `nth()`, and visible filters carefully. They can hide locator
ambiguity if a better user-facing locator exists.

#### Strict mode

If an action locator matches multiple elements, Playwright fails instead of guessing.
That is a quality signal: make the locator specific.

### When to use it, when not, trade-offs

**Use:** role + name first, then label, placeholder, text, then test id for a stable contract, and CSS/XPath only when nothing user-facing works.

**Do not:** use `nth()`, `first()` or `last()` to silence ambiguity when a better locator exists; chain long DOM paths.

**Trade-off:** role and label locators need accessible markup. If the element has no role or name, that may be an accessibility bug too.

### Worked examples and exact surface to remember

```typescript
await page.getByRole('button', { name: 'Save' }).click();
await page.getByLabel('Password').fill('secret');
await expect(page.getByText('Submitted')).toBeVisible();
```

**Does:** the three everyday calls. **You see:** a click, a filled field, and an assertion that waits up to 5 s.

```typescript
await page.getByText('Submitted', { exact: true }).click();
await page.getByRole('button', { name: /submit/i }).click();
```

**Does:** `exact: true` matches the full text; a regex matches by pattern (add the `i` flag, as in `/submit/i`, for case-insensitive). **You see:** a click, or a strict mode error if several elements match [docs: locators#strictness].

```typescript
await page.locator('article', {
  has: page.getByRole('heading', { name: 'Billing' })
});
```

**Does:** finds an `article` that contains a heading named Billing. **You see:** a locator scoped to that card; nothing runs until you act on it.

```typescript
await page
  .getByRole('listitem')
  .filter({ hasNotText: 'Out of stock' })
  .getByRole('button', { name: 'Buy' })
  .click();
```

**Does:** clicks Buy only on items not marked out of stock. **You see:** one click; strict mode error if several in-stock items match.

Config custom test id:

```typescript
export default defineConfig({
  use: { testIdAttribute: 'data-pw' }
});
```

**Does:** changes the test-id attribute that `getByTestId` reads. **You see:** `getByTestId('x')` now matches `data-pw="x"` instead of `data-testid` [docs: locators#locate-by-test-id, test-use-options].

### Broken -> fixed

**Trap: an ambiguous locator.**

```typescript
await page.getByRole('button', { name: 'Save' }).click();   // page has "Save" and "Save draft"
```

**Does:** `name: 'Save'` is a case-insensitive substring match unless you pass `exact`, so it matches both buttons [docs: api/class-page, getByRole `name` option]. **You see:** the click throws a "strict mode violation" error, because locators are strict and throw when more than one element matches [docs: locators#strictness]. TODO(verify): the exact error text.

**Fixed:** make the locator exact, or scope it.

```typescript
await page.getByRole('button', { name: 'Save', exact: true }).click();
```

**Does:** matches only the button named exactly Save. **You see:** one click and a green test. Do not "fix" it with `.first()`; that hides the ambiguity.

### Commands to run

```bash
npx playwright codegen https://demo.playwright.dev/todomvc   # click around; it writes locators for you
npx playwright test --ui                                      # use the locator picker in UI mode
npx playwright test --debug                                   # Inspector: pick a locator, see it highlighted
```

**Does:** three ways to find a good locator. **You see:** `codegen` opens a browser plus the Inspector and writes `getByRole(...)`-style lines as you click (use it to learn, then clean the output). In `--debug` runs you can also type `playwright.locator('...')` in the browser console to try a locator live.

### Manual angle

Manual testers describe elements like users do: "click Save", "open row for Alex",
"fill Email". Good Playwright locators follow that same language.

### Automation angle

Use stable, user-meaningful locators:

- role/name for interactive elements,
- label for fields,
- text for messages,
- test id for stable app contracts,
- filters for repeated rows/cards,
- CSS/XPath only as fallback.

Trade-off: role/label locators need accessible UI. That is a good pressure because it
improves product quality.

### Quick revision points

- Locator is lazy.
- Role/name is usually best.
- Test id is stable but less user-facing.
- Strict mode is useful.
- `has`, `hasNot`, `hasText`, `hasNotText`, `and`, `or` are important follow-up syntax.
- `first/last/nth` are fallback tools, not locator strategy.
- CSS/XPath are fallback.

### Try it (10 minutes)

1. Open https://demo.playwright.dev/todomvc, add three todos (one, two, three) and run `npx playwright codegen https://demo.playwright.dev/todomvc` to see the locators it suggests.
2. Write this test:

```typescript
await page.getByRole('listitem').filter({ hasText: 'two' }).getByRole('checkbox').check();
await expect(page.getByRole('listitem').filter({ hasText: 'two' })).toHaveClass(/completed/);
```

**Does:** ticks only the 'two' row. **You see:** pass; that row gets the `completed` class.
3. Now delete the `.filter(...)` part and rerun. **You see:** a strict mode violation, because the locator now matches one checkbox per todo [docs: locators#strictness]. Fix it with scoping, not `.first()`.

## Project example

**How I would set this up (standard practice):** role locators for user-facing actions, test ids where a stable contract is needed, and for repeated rows/cards scope to the row/card first and then locate the action inside it.

TODO(practice-project): replace with the real practice project.
TODO(verify): the locator conventions actually used in BASES_PLAYWRIGHT (resume does not state them).

## Answer (say this)

> A Playwright locator is a lazy query that re-finds the element every time you act or assert, so there are no stale element references. My priority is user-facing first: role with accessible name, then label, then text, then test id as an agreed contract with developers, and CSS or XPath only as a fallback. For repeated rows or cards I scope to the row first, then locate the button inside it. Strict mode fails when a locator matches several elements, and I fix that by making the locator specific, not by adding first. The trade-off is that role locators need accessible markup, which is a useful pressure on the product.


## Common interview Q&A

### Q: Preferred locator strategy?

Role/name first, label for fields, text for messages, test id for stable contracts,
CSS/XPath as fallback.

### Q: What is strict mode violation?

The locator matched multiple elements when Playwright needed one. Fix by scoping or
filtering, not blindly adding `first()`.

### Q: When use `getByTestId`?

When user-facing locators are dynamic, localized, or not specific enough, and the team
wants an explicit automation contract.

### Q: How do you handle repeated buttons?

Scope to the row/card first, then locate the button inside it.

### Q: When would you use `or()` locator?

When either of two states may appear, such as the expected button or a security dialog.
If both appear, it can still cause strict mode, so handle that deliberately.

### Q: Is `nth()` bad?

Not always, but it is fragile if order can change. Use it only when position/order is
itself the behavior or no better unique locator exists.

## Weak areas to watch

- Using CSS classes as default.
- Using `nth()` to hide ambiguity.
- Using `getByText` for buttons where `getByRole` is better.
- Not passing accessible name with role locator.
- Treating locator as a stored element.
- Using long XPath because of Selenium habit.
- Ignoring strict mode instead of fixing the locator.

## Key takeaway

> **Locators are lazy and user-facing first (role, label, text, test id); scope instead of using first/nth, and treat strict mode as a signal.**
