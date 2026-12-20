# HTTP Methods: GET, POST, PUT, PATCH, DELETE

## What it is

HTTP methods tell a server what to do with a resource: GET reads, POST creates, PUT replaces, PATCH partially updates, DELETE removes. In Playwright each has a call on APIRequestContext (`request.get`, `post`, `put`, `patch`, `delete`).

The syntax is easy. The testing value is in the semantics: what each method should do, which status it should return, and which repeats are safe. It sits in the API test layer, below the UI.

## Why it matters

The interviewer is not checking syntax. "What is the difference between PUT and PATCH?" checks whether you would notice an API that returns 200 for a failed operation, or a DELETE that breaks on repeat.

- **Weak answer:** lists the five verbs and what they do.
- **Strong SDET answer adds:** safe versus idempotent, the right success codes (201, 204), negative cases (400, 401/403, 404), and why these are API-level checks a UI test cannot see.

## Topic breakdown

### How it works, in plain words

HTTP defines a contract per method. A method is **safe** if it should not change server state (GET). It is **idempotent** if repeating the same request leaves the same end state (GET, PUT, DELETE; PATCH depends on the design; POST is not). Networks and clients retry, so a non-idempotent operation behind a retry can create duplicates, and a DELETE that fails on the second call can break a retry. Because the contract is predictable, an API tester can check not just "did it work" but "did it follow the contract", which is where many real bugs live. Real APIs vary, so always confirm against the API's own documentation.

### Main subtopics, terms and exact wording

#### Method semantics reference

| Method | Purpose | Typical success | Safe | Idempotent |
|---|---|---|---|---|
| GET | Read | 200 | Yes | Yes |
| POST | Create (or trigger an action) | 201 (with `Location`), or 200 | No | No |
| PUT | Replace the whole resource | 200 or 204 (201 if it creates) | No | Yes |
| PATCH | Update part of a resource | 200 or 204 | No | Not guaranteed; depends on the operation |
| DELETE | Remove | 204 or 200 | No | Yes (end state same; second call may be 404) |
| HEAD / OPTIONS | Headers only / allowed methods | 200 / 204 | Yes | Yes |

Safe means no side effects. Idempotent means the same end state if repeated. [docs: class-apirequestcontext for the calls; method semantics come from the HTTP specification, not from Playwright.]

#### Request options

| Option | Use |
|---|---|
| `data` | JSON body (object) |
| `params` | Query string, e.g. `{ role: 'admin', page: 2 }` |
| `headers` | Extra headers |
| `multipart` | File upload |
| `form` | URL-encoded form |
| `timeout` | Default 30000 ms |
| `failOnStatusCode` | Unset by default; `true` throws on non-2xx/3xx |

#### Negative cases worth testing

| Case | Expect |
|---|---|
| Bad payload | 400 (or 422), useful message, never 500 |
| No / invalid token | 401 |
| Valid token, wrong role | 403 |
| Missing resource | 404, not an empty 200 |
| Duplicate create | Per contract: 409 or a second record |
| Wrong method on an endpoint | 405 |

Full status code table: `01_TESTING_FUNDAMENTALS/14_HTTP_Status_Codes_For_Testers.md`.

### When to use it, when not, trade-offs

**Use:** API tests for each method that carries business risk, and especially the negative cases and repeat behaviour.

**Do not:** assume every API follows REST rules (some use POST for everything, or return 200 with an error body); test against the documented contract, and raise a mismatch as a question or defect.

**Trade-offs:**
- Strict semantic checks catch real bugs but fail on APIs that legitimately differ, so confirm the contract first.
- Testing every endpoint deeply is expensive; prioritise by risk and repetition (critical flows deep, low-risk reads a smoke check).
- A repeat test on DELETE or PUT needs cleanup so the data does not pile up.

### Worked examples and exact surface to remember

**1. GET with query parameters.**

```typescript
const response = await request.get('/api/users', {
  params: { role: 'admin', page: 2 },
});
expect(response.status()).toBe(200);
```

**Does:** sends `GET /api/users?role=admin&page=2` [docs: class-apirequestcontext]. **You see:** a pass on 200; a failure message with the received code otherwise.

**2. POST create, expecting 201.**

```typescript
const response = await request.post('/api/users', {
  data: { email: 'user@example.com', role: 'admin' },
});
expect(response.status()).toBe(201);
const body = await response.json();
expect(body.id).toBeDefined();
```

**Does:** creates a user and checks the status and that an id came back. **You see:** `Expected: 201 / Received: 200` if the API uses the wrong code. Whether 200 or 201 is correct depends on the API contract.

**3. PUT replaces the whole resource.**

```typescript
await request.put('/api/users/1', {
  data: { email: 'new@example.com', role: 'admin', name: 'Alex' },
});
const response = await request.get('/api/users/1');
expect(await response.json()).toMatchObject({ email: 'new@example.com', name: 'Alex' });
```

**Does:** replaces the user, then re-reads it to confirm the stored result. **You see:** a failure if the write did not persist.

**4. PATCH changes only what you send.**

```typescript
await request.patch('/api/users/1', { data: { role: 'viewer' } });
const user = await (await request.get('/api/users/1')).json();
expect(user.role).toBe('viewer');
expect(user.email).toBe('new@example.com');   // untouched field still there
```

**Does:** updates one field and checks the others were left alone. **You see:** a failure if PATCH wiped other fields.

**5. DELETE and repeat.**

```typescript
const first = await request.delete('/api/users/1');
expect([200, 204]).toContain(first.status());

const second = await request.delete('/api/users/1');
expect([204, 404]).toContain(second.status());   // never 500
```

**Does:** deletes, then deletes again. **You see:** a failure if the repeat returns 500. Which of 204 or 404 is right on the second call depends on the contract.

**6. Idempotency of PUT.**

```typescript
const payload = { email: 'new@example.com', role: 'admin', name: 'Alex' };
await request.put('/api/users/1', { data: payload });
const a = await (await request.get('/api/users/1')).json();
await request.put('/api/users/1', { data: payload });
const b = await (await request.get('/api/users/1')).json();
expect(b).toEqual(a);
```

**Does:** sends the same PUT twice and compares the stored state. **You see:** a failure if a side effect (for example a changing version counter) alters state. If `updatedAt` legitimately changes, compare only the fields under test.

**7. Negative cases, `failOnStatusCode`.**

```typescript
const bad = await request.post('/api/users', {
  data: { email: 'not-an-email' },
  failOnStatusCode: false,
});
expect(bad.status()).toBe(400);
```

**Does:** sends bad input and asserts the status. **You see:** a pass on 400. `failOnStatusCode: false` is already the default; writing it makes the intent clear. Setting `true` would throw on the 400 instead.

**8. File upload.**

```typescript
await request.post('/api/upload', {
  multipart: { file: { name: 'data.csv', mimeType: 'text/csv', buffer: Buffer.from('a,b,c') } },
});
```

**Does:** uploads an in-memory file as `multipart/form-data`. **You see:** the response status; also test oversize, wrong type and empty file.

### Broken -> fixed

**Trap: asserting only "not an error".**

```typescript
const response = await request.get('/api/users/99999');
expect(response.ok()).toBeTruthy();
```

**Does:** passes if the API returns 200 with an empty body for a missing user. **You see:** a green test while the UI shows a blank page and no error.

**Fixed:** assert the contract: `expect(response.status()).toBe(404)`, and check the error body has a message.

**Second trap (old note error):** PUT with a partial body is a spec question, not always a bug. REST says PUT replaces, so omitted fields should be cleared, but some APIs implement PUT as partial update by design. Check the documentation before reporting a defect.

### Commands to run

```bash
npx playwright test api/users.spec.ts          # one API spec
npx playwright test -g "DELETE"                # tests whose title matches
npx playwright test --repeat-each=3            # repeat to expose state problems
npx playwright test --workers=1                # rule out parallel data clashes
npx playwright show-report                     # open the report
```

**Does:** run, filter and repeat the method tests [docs: test-cli]. **You see:** pass/fail per test; `--repeat-each` makes a non-idempotent or non-cleaned-up test fail on the second run.

### Manual angle

In Postman or curl, send each method and check the status, headers and body, then send DELETE and PUT twice. The same exploratory checks (repeat, wrong role, missing id) are the cases to automate.

### Automation angle

Automate the contract: right code per method, negative cases, role checks, repeat behaviour. Keep these at API level; a UI test cannot see a wrong status code if the page still renders. Best level: API.

### Checklist

- Correct success code asserted per method (per contract).
- Re-read the resource after write to confirm persistence.
- PUT and DELETE repeat safely; no 500.
- GET has no side effects.
- 400 with a useful message for bad input; 401 vs 403 for auth; 404 for missing.
- File limits and types covered.
- Coverage chosen by risk, not endpoint count.

### Quick revision points

- GET safe; PUT and DELETE idempotent; POST neither; PATCH depends.
- 201 for create, 204 for delete, if the contract says so.
- Missing resource: 404, not an empty 200.
- `failOnStatusCode` is unset by default.
- Confirm the contract before filing a "spec violation".

### Try it (10 minutes)

1. Use a public demo REST API. Write a POST that creates a record and assert the status.
2. GET it back and assert the fields.
3. PUT it twice with the same body and compare both reads.
4. DELETE it twice and print both statuses; then GET a missing id and note the code.

**You see:** the real behaviour of that API; some demo APIs fake writes, so note any surprise and do not assume it is a bug.

## Project example

**REAL (resume):** BASES_PLAYWRIGHT_AUTOMATION (Jan 2025 - present): Playwright TypeScript UI E2E framework with API-assisted data setup/cleanup, reusable fixtures, meaningful assertions, review gates for AI-assisted drafts, and CI-ready execution on Azure DevOps. Legacy: CIP_LEGACY_AUTOMATION used RestAssured with Selenium Java, TestNG, Maven and Jenkins for UI/API validation.

**How I would set this up (standard practice):** one spec per resource with create, read, update, delete tests, a negative-case group (bad input, no token, wrong role, missing id), and a repeat check on PUT and DELETE; cleanup in `afterEach` or a fixture.

TODO(verify): the resume states API-assisted setup/cleanup and RestAssured suites, not which methods or defects were found. Removed from the old note: "heavy API validation... a large part of that role", "the one I've found most valuable", and the claim of having found the 200-with-empty-body bug. Use these as examples of what to look for, not as past findings.
TODO(practice-project): replace the standard-practice example with the real practice project.

## Answer (say this)

> The five methods map to operations: GET reads, POST creates, PUT replaces, PATCH updates part of a resource, DELETE removes it. What I test is the semantics: GET should be safe, PUT and DELETE should be idempotent, and POST creates a new resource each time. I assert the right status codes, such as 201 for create, and the negative cases: bad input gives 400, a wrong role gives 403, a missing resource gives 404, never an empty 200. These are API-level checks a UI test cannot see, because the page can still render fine. I confirm each expectation against the API contract first.

## Common interview Q&A

### Q1: What is the difference between PUT and PATCH?

PUT replaces the whole resource; PATCH changes only the fields sent. A PUT with a partial body should clear the rest, but some APIs treat it as partial by design, so I check the contract before calling it a bug.

### Q2: What does idempotent mean and why does it matter?

The same request repeated leaves the same end state. Clients and networks retry, so a non-idempotent PUT or DELETE can duplicate effects or fail on the retry. Side effects such as a notification in a DELETE handler are where it breaks.

### Q3: Is DELETE idempotent if the second call returns 404?

Yes. Idempotent is about server state, not the response code: the resource is gone either way. A 500 on the second call would be a bug.

### Q4: How would you test error handling?

Send bad input and assert 400 with a useful message, send no token for 401, a wrong role for 403, a missing id for 404. Never accept a 500 or an empty 200.

### Q5: How do you test file uploads?

`multipart` on the request. Beyond the happy path: oversize, wrong MIME type, empty file.

### Q6: Should you test every endpoint?

No. Risk and repetition decide: critical flows get depth including error paths; low-risk reads get a smoke check. Every test is maintenance.

### Q7: POST returned 200 instead of 201. Bug?

Check the contract. If it says 201, report it as a mismatch; if the API documents 200, the test expectation is wrong.

## Weak areas to watch

- Testing only happy paths.
- Accepting 200 for everything.
- Skipping idempotency and repeat checks.
- Forgetting authorization (same call, different role).
- Declaring a "spec violation" without checking the API's own contract.
- Claiming defects found on a past project that the resume does not state.

## Key takeaway

> **The syntax is trivial; the semantics are the interview: right status codes, safe and idempotent behaviour, and negative cases, checked at API level against the contract.**
