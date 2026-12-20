# Response Validation: Asserting on API Responses

## What it is

Response validation is deciding what to check when an API answers: the status code, the headers, the body values, the shape and types, and the quality of error responses. The goal is a test that fails when the API breaks its contract, and stays green when the API changes in a harmless way, such as adding a field.

It solves the "green but useless" test: one that asserts only `200`. It sits at the end of every API test and every API-assisted setup call.

## Why it matters

The interviewer is checking: do you assert meaningfully, or just check for 200?

- **Weak answer:** "I check the status code is 200."
- **Strong SDET answer adds:** layers (status, headers, values, shape), `toMatchObject` over `toEqual` for stability, shape checks for dynamic values, no assumed array order, actionable error bodies, and schema validation only where the contract is critical.

## Topic breakdown

### How it works, in plain words

A response has four parts you can check: status, headers, body, and timing. A test that checks only the status proves the request finished, not that the answer is right. Checking everything, an exact match of the whole body, is brittle: when the API adds a harmless field, the test breaks, and people learn to update assertions without reading them. The balanced approach is to assert the **contract**: the fields the test is about, plus the shape and types of the fields consumers rely on, and ignore the rest. Playwright's `expect` supports this with `toMatchObject`, asymmetric matchers (`expect.any(Number)`), and `expect(response).toBeOK()`. [docs: test-assertions]

### Main subtopics, terms and exact wording

#### Layers of assertion

| Layer | Check | Always? |
|---|---|---|
| Status | The exact expected code, not just 2xx | Yes |
| Headers | `content-type`, caching, security headers | Key ones |
| Values | The fields the test is about | Yes |
| Shape and types | `toMatchObject` with `expect.any(...)` | Yes |
| Full body | `toEqual` on the whole body | No, too brittle |
| Schema | A JSON-schema or schema-library check | Critical contracts only |
| Timing | Response time against a budget | Only if a budget exists (see non-functional note) |

#### Assertion surface

| Assertion | Meaning |
|---|---|
| `expect(response.status()).toBe(200)` | Exact code |
| `expect(response.ok()).toBeTruthy()` | Any 2xx |
| `await expect(response).toBeOK()` | Playwright's built-in 2xx check, prints the body on failure [docs: test-assertions] |
| `toMatchObject({...})` | Listed fields match; extra fields ignored |
| `toEqual(...)` | Exact deep equality |
| `expect.any(Number)` / `expect.any(String)` | Type match for dynamic values |
| `toContain` / `toHaveLength` | Containment and size |
| `expect.soft(...)` | Records a failure, keeps going |
| `expect.poll(...)` | Re-checks an API call until it passes or times out |

#### Dynamic values

IDs, timestamps and tokens change every run. Assert the shape: type, regex, or "parses and is not in the future".

### When to use it, when not, trade-offs

**Use:** `toMatchObject` for most checks; exact `toEqual` only for small, stable, fully-specified bodies (for example an error object you own); schema checks for contracts other teams or the front end depend on.

**Do not:** assert whole bodies, array positions that are not documented, or exact generated values.

**Trade-offs:**
- Loose checks survive API growth but can miss an unexpected extra field (for example a leaked internal field); cover that with a targeted `not.toHaveProperty` check on sensitive data.
- Schema validation catches type drift but needs setup and maintenance. A library such as Zod or Ajv is not part of the resume skills list, so treat it as optional and not as a claimed skill. TODO(verify): which schema approach (if any) is used on the real project.
- More assertions means more maintenance; assert what the test is about.

### Worked examples and exact surface to remember

**1. Status, then body.**

```typescript
const response = await request.get('/api/users/1');
expect(response.status()).toBe(200);
const body = await response.json();
expect(body.email).toBe('user@example.com');
```

**Does:** checks the exact code and one business field. **You see:** `Expected: "user@example.com" / Received: ...` if the value is wrong. A bare status check would have passed.

**2. Headers.**

```typescript
expect(response.headers()['content-type']).toContain('application/json');
```

**Does:** checks the body is JSON; header names are lower-case in `headers()` [docs: class-apiresponse]. **You see:** a failure if a proxy returns an HTML error page with status 200.

**3. Shape and types, ignoring extra fields.**

```typescript
expect(body).toMatchObject({
  id: expect.any(Number),
  email: expect.any(String),
  createdAt: expect.any(String),
});
```

**Does:** requires these fields and types, ignores everything else [docs: test-assertions]. **You see:** a pass if a new field appears; a failure if one disappears or changes type.

**4. Dynamic timestamp.**

```typescript
expect(body.createdAt).toMatch(/^\d{4}-\d{2}-\d{2}/);
expect(new Date(body.createdAt).getTime()).toBeLessThanOrEqual(Date.now());
```

**Does:** checks the format and that the time is not in the future. **You see:** a failure for a bad format or clock/timezone bug. Client and server clocks can differ slightly, so allow a small margin if the test environment is remote.

**5. Arrays without assuming order.**

```typescript
expect(Array.isArray(body.items)).toBeTruthy();
expect(body.items.length).toBeGreaterThan(0);
expect(body.items[0]).toMatchObject({ id: expect.any(Number), name: expect.any(String) });
expect(body.items.map((i: { name: string }) => i.name)).toContain('Alpha');
```

**Does:** checks type, non-empty, element shape, and containment instead of a fixed position. **You see:** stable results even when the API returns items in a different order.

**6. Error responses.**

```typescript
const response = await request.post('/api/users', { data: { email: 'not-an-email' } });
expect(response.status()).toBe(400);
const error = await response.json();
expect(error.message).toBeTruthy();
```

**Does:** checks a 400 comes with a message the UI could show. **You see:** a failure if the error body is empty. Field names such as `error.field` depend on the API; use what the contract defines.

**7. Built-in OK check.**

```typescript
await expect(response).toBeOK();
```

**Does:** passes for 200-299; on failure it reports the status and body [docs: test-assertions]. **You see:** a more useful failure message than `ok()` with `toBeTruthy()`.

**8. Optional schema check (generic).**

```typescript
// Pseudocode shape: validate(body, userSchema) returns errors, or an empty list
const errors = validate(body, userSchema);
expect(errors).toEqual([]);
```

**Does:** shows the idea of a schema check with any library; no specific tool is claimed. **You see:** a list of the field paths that violate the schema.

### Broken -> fixed

**Trap: assert only the status.**

```typescript
test('gets user', async ({ request }) => {
  const response = await request.get('/api/users/1');
  expect(response.status()).toBe(200);
});
```

**Does:** passes even if the body is `{}` or the wrong user. **You see:** green, and zero real protection.

**Fixed:** add the fields under test and the shape:

```typescript
const body = await response.json();
expect(body).toMatchObject({ id: 1, email: expect.any(String) });
```

**Does:** fails when the id is wrong or the email is missing or not a string. **You see:** a diff of expected versus received.

**Second trap: `toEqual` on the full body.** Every added field fails the test. Replace with `toMatchObject` on the fields that matter.

### Commands to run

```bash
npx playwright test api/ --reporter=list     # per-test lines in the console
npx playwright test --trace on               # keep traces to see responses
npx playwright show-report                   # open the HTML report
npx playwright test --update-snapshots       # only if using snapshot assertions
```

**Does:** run tests and inspect failures [docs: test-cli]. **You see:** the diff of expected versus received in the failure; the trace/report shows request and response details. TODO(verify): whether the trace shows API response bodies for `request`-only tests; check in a real run.

### Manual angle

In Postman or the browser dev tools, read the response and ask: right status, right fields, right types, useful error? Those questions become the layers above. A tester's exploratory eye also spots odd extra data (internal ids, stack traces).

### Automation angle

Automate the contract and the high-risk values; keep tests independent of the order of arrays and of generated values. Best level: API. Use `expect.soft` when several independent checks in one response should all be reported.

### Checklist

- Exact status asserted, not only `ok()`.
- `toMatchObject` for shape, not `toEqual` for whole bodies.
- Types with `expect.any(...)`.
- Dynamic values by shape.
- No array-order assumption unless documented.
- Error bodies asserted as useful.
- Schema check only on critical contracts.
- Every assertion can actually fail.

### Quick revision points

- Contract, not payload.
- Status alone proves nothing.
- `toMatchObject` ignores extras; `toEqual` does not.
- Dynamic values: assert type or regex.
- Order is not guaranteed unless documented.
- A 400 with an empty body is a usability bug.

### Try it (10 minutes)

1. Call a public demo API list endpoint with `request.get`.
2. Assert status, `Array.isArray`, non-empty, and the shape of `items[0]` with `toMatchObject`.
3. Change one expected type (for example `expect.any(String)` to `expect.any(Number)`) and watch it fail.
4. Add a deliberate wrong value to a field assertion and read the failure diff.

**You see:** a readable diff showing which field or type did not match.

## Project example

**REAL (resume):** BASES_PLAYWRIGHT_AUTOMATION (Jan 2025 - present): Playwright TypeScript UI E2E framework with API-assisted data setup/cleanup, reusable fixtures, meaningful assertions, review gates for AI-assisted drafts, and CI-ready execution on Azure DevOps. The resume lists "meaningful assertions" as part of that framework.

**How I would set this up (standard practice):** a small helper `expectOk(response)` that checks status and returns the parsed body, `toMatchObject` shapes for each resource kept next to the tests, and error-response checks for each negative case. Schema checks only on contracts shared with other teams.

TODO(verify): the resume says "meaningful assertions" but not how they were applied to API responses or which library, if any, was used for schemas. Removed from the old note: "the most common form of test debt I look for in review" and the Zod example presented as a technique used (Zod is not on the resume). Say the principle, not a history.
TODO(practice-project): replace the standard-practice example with the real practice project.

## Answer (say this)

> I assert the contract, not the whole payload. For every API response I check the exact status code, the specific fields the test is about, and the shape and types of what consumers depend on, using toMatchObject so an added field does not break the test but a removed or retyped field does. Dynamic values like ids and timestamps I check by type or pattern, and I do not assume array order. I also assert error responses carry a useful message. A test that only checks for 200 passes while the body is wrong, so it adds coverage numbers and no protection. I add schema validation only on critical contracts.

## Common interview Q&A

### Q1: What do you assert on an API response?

Status code, the fields the test is about, and shape with types. Not the entire body: `toMatchObject` catches removals and type changes and ignores harmless additions.

### Q2: How do you handle dynamic values?

By shape: `expect.any(Number)` for ids, a regex or date parse for timestamps, plus a not-in-the-future check, which catches clock and timezone bugs.

### Q3: A test asserts 200 and passes, but the feature is broken. What went wrong?

The assertion proves the request completed, not that the answer is right. Add value and shape assertions. Green with a weak assertion is worse than red, because red gets fixed and green gets trusted.

### Q4: When would you use schema validation?

For critical contracts that other teams or the front end depend on, to catch type drift and invalid enum values. Elsewhere field assertions are enough; schema work needs setup and upkeep.

### Q5: How do you test a list endpoint?

Type, non-empty, shape of an element, and containment. I do not assert `items[0]` unless ordering is documented.

### Q6: Why `toMatchObject` and not `toEqual`?

`toEqual` is an exact match, so any additive change fails the test. `toMatchObject` checks the named fields only.

### Q7: Do you assert the error body?

Yes. A 400 with an empty body is correct but unusable; I check there is a message the UI can show.

## Weak areas to watch

- Stopping at `status === 200`.
- `toEqual` on whole bodies.
- Asserting exact generated values.
- Assuming array order.
- Skipping error-body assertions.
- Naming a schema library as a skill when it is not on the resume.
- Claiming a past review practice or defect the resume does not state.

## Key takeaway

> **Assert the contract, not the payload: exact status, the fields under test, shape and types with `toMatchObject`, and useful error bodies.**
