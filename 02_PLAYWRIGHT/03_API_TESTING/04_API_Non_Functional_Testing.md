# API Non-Functional Testing

## What it is

Non-functional API testing checks **how well** an API behaves, not only whether the happy path works. Functional: "Does `POST /users` create a user?" Non-functional: "Is it secure, fast enough, stable under bad input, and does it return useful errors without leaking internal details?"

It covers security and authorization, error quality, performance, reliability, schema stability and compatibility. It sits after the functional API tests in the lifecycle, chosen by risk.

## Why it matters

The interviewer is checking whether you think beyond "status and body". An endpoint can return correct data and still be slow, insecure, unstable or leak internals.

- **Weak answer:** "I check the status code and the response body."
- **Strong SDET answer adds:** 401 versus 403, a resource-ownership check (IDOR), 4xx not 500 for bad input, useful errors without stack traces, response-time budgets, rate limiting where it exists, contract stability, and the honest line between a functional-test tool (Playwright) and a load tool (JMeter).

## Topic breakdown

### How it works, in plain words

After the functional checks pass, you ask "what could go wrong around this endpoint?" and test those risks. Security checks send requests that should be refused (no token, wrong role, someone else's id) and confirm they are. Error checks send bad input and confirm a controlled 4xx with a useful body, not a 500 or a stack trace. Performance checks compare response time to an agreed budget for important endpoints; real load behaviour needs a load tool that sends many users at once, since a single Playwright request measures one call, not capacity. Contract checks make sure fields the UI relies on do not vanish or change type. You choose checks by endpoint risk, not blanket.

### Main subtopics, terms and exact wording

#### Non-functional checklist

| Area | What to test | Example |
|---|---|---|
| Authentication | No token, invalid token, expired token | 401 |
| Authorization | Valid token, wrong role | 403 |
| Object-level access (IDOR) | User A asks for user B's resource | 403 or 404, per design |
| Error quality | Clear 4xx for bad input | No stack trace; useful message |
| Input validation | Wrong type, missing field, too long, boundary | 400, never 500 |
| Sensitive data | No password, token or internal id in body or headers | Response check |
| Performance | Response time within a budget, if one is defined | Threshold assertion |
| Rate limiting | Too many requests handled | 429 if supported |
| Idempotency | Repeat of a safe or idempotent call | See HTTP methods note |
| Schema stability | Fields and types stay stable | `toMatchObject` / schema |
| Compatibility | Old clients not broken by changes | Optional and new fields handled |

#### Status codes to separate

| Code | Meaning | Common mix-up |
|---|---|---|
| 400 | Malformed or invalid request | Some APIs use 422 for validation |
| 401 | Not authenticated (missing/invalid/expired token) | Confused with 403 |
| 403 | Authenticated but not allowed | Some APIs return 404 to hide existence |
| 404 | Not found | Empty 200 instead |
| 429 | Too many requests | Check `Retry-After` header if present |
| 500 | Server error | Must not be the answer to bad input |

#### Playwright versus a load tool

| | Playwright API test | Load tool (JMeter) |
|---|---|---|
| Question answered | Is this call correct, and fast enough once? | How does the API behave under many users? |
| Output | Pass/fail on assertion | Throughput, errors, percentiles (P90/P95) |
| Fit | Functional + simple timing guard | Standard vs peak traffic |

### When to use it, when not, trade-offs

**Use:** auth and authorization checks for every protected endpoint family; validation and error checks for create/update endpoints; a timing guard on critical reads.

**Do not:** use Playwright for load or stress, and do not treat deep penetration testing as part of normal API automation (it is specialist work). Authorization checks, though, belong in automation.

**Trade-offs:**
- A strict timing assertion in a shared test environment can be flaky; use a generous budget or track the trend instead of one hard number.
- Rate-limit tests can lock the test account or other tests out; run them in isolation with a dedicated account.
- What the API returns for bad input depends on where validation lives (gateway, controller or service), so confirm the contract.

### Worked examples and exact surface to remember

**1. Missing and invalid token.**

```typescript
test('rejects a missing token', async ({ playwright }) => {
  const anon = await playwright.request.newContext({ baseURL: process.env.API_URL });
  const response = await anon.get('/api/me');
  expect(response.status()).toBe(401);
  await anon.dispose();
});
```

**Does:** calls a protected endpoint with a context that has no Authorization header [docs: api-testing]. **You see:** a pass on 401; a failure with the received code if the endpoint is open.

**2. Wrong role.**

```typescript
test('viewer cannot delete a user', async ({ viewerApi }) => {   // fixture holding a viewer token
  const response = await viewerApi.delete('/api/users/1');
  expect(response.status()).toBe(403);
});
```

**Does:** uses a viewer-role context (a custom fixture, see the auth note) to attempt an admin action. **You see:** 403 on a correct API; a success code shows a missing permission check.

**3. Another user's resource (IDOR).**

```typescript
test('user A cannot read user B order', async ({ userAApi }) => {
  const response = await userAApi.get(`/api/orders/${process.env.USER_B_ORDER_ID}`);
  expect([403, 404]).toContain(response.status());
});
```

**Does:** asks for a resource owned by another account. **You see:** a failure if the API returns 200 with the data. The correct code (403 or 404) depends on API design.

**4. Wrong type for a numeric field.**

```typescript
test('rejects a string for a numeric field', async ({ request }) => {
  const response = await request.post('/api/users', {
    data: { name: 'Alex', age: 'twenty' },
  });
  expect(response.status()).toBe(400);
  const body = await response.json();
  expect(body.message).toContain('age');
});
```

**Does:** sends a string where a number is expected. **You see:** 400 with a message naming `age` if validation is controlled; a 500, or a silent conversion, is a defect. Some APIs return 422, so match the contract. The request normally reaches the server or gateway, which should reject it.

**5. No sensitive data in the response.**

```typescript
const body = await response.json();
expect(body).not.toHaveProperty('password');
expect(JSON.stringify(body)).not.toMatch(/stack|Exception|at .*\.java/i);
```

**Does:** checks a user response does not include a password field or a stack trace. **You see:** a failure naming the leaked item. Adapt the pattern to your stack; a regex is a coarse guard, not a security scan.

**6. Simple response-time guard.**

```typescript
const start = Date.now();
const response = await request.get('/api/search', { params: { q: 'alex' } });
const elapsed = Date.now() - start;
expect(response.ok()).toBeTruthy();
expect(elapsed).toBeLessThan(2000);   // budget agreed with the team
```

**Does:** times one call and compares it to a budget. **You see:** a failure if over budget. This is a smoke guard for one call, not a load test; the 2000 ms figure is an example, not a standard.

**7. Rate limiting (only if supported).**

```typescript
const codes: number[] = [];
for (let i = 0; i < 30; i++) {
  codes.push((await request.get('/api/ping')).status());
}
expect(codes).toContain(429);
```

**Does:** sends repeated requests and expects a 429 at some point. **You see:** a failure if the API never limits. Only run where a limit is documented, with a dedicated account.

### Broken -> fixed

**Trap: only checking the happy path with a valid token.**

```typescript
test('gets orders', async ({ authApi }) => {
  const response = await authApi.get('/api/orders');
  expect(response.status()).toBe(200);
});
```

**Does:** passes while the endpoint is open to anyone or shows other users' orders. **You see:** green and no security coverage.

**Fixed:** add explicit auth cases (no token 401, wrong role 403, other user's id 403/404), as in examples 1-3.

**Second trap: "bad input means 400" as a rule.** Some systems return 422 or a gateway error. Say "a controlled 4xx, typically 400", and assert what the contract says.

### Commands to run

```bash
npx playwright test api/security/            # run the security folder
npx playwright test --grep @security         # run tagged tests
npx playwright test --workers=1              # run rate-limit tests alone
npx playwright test --repeat-each=5          # check timing guards for flakiness
npx playwright show-report                   # open the report
```

**Does:** run and tag the non-functional groups [docs: test-cli]. **You see:** pass/fail per group; a flaky timing test shows up as a mixed result across repeats.

JMeter (outside Playwright): a test plan is run in non-GUI mode, `jmeter -n -t plan.jmx -l results.jtl`, then results are analysed for percentiles. TODO(verify): confirm the exact flags against the JMeter docs, and what the real project plans looked like; the resume states only the outcome (see Project example).

### Manual angle

Manually: try the endpoint with no token, another user's token, a changed id, an oversized or wrong-type field, and read the error text for leaked internals. Exploratory security thinking decides which cases to automate.

### Automation angle

Automate authorization matrices (role by endpoint), validation cases, sensitive-data checks and a timing guard in the API layer; keep load, stress and penetration work in specialist tools and runs. Best level: API, with load in a separate tool and CI stage.

### Checklist

- 401 for no or expired token; 403 for wrong role.
- Another user's resource refused.
- Bad input gives a controlled 4xx, never 500.
- Errors useful, with no stack trace.
- No sensitive fields in responses.
- Timing guard only against a real budget.
- Rate limit tested where it exists.
- Contract fields and types stable.
- Load testing in a load tool.

### Quick revision points

- Functional = does it work; non-functional = how well and how safely.
- 401 not logged in, 403 not allowed.
- IDOR: change the id, expect refusal.
- Bad input must not be a 500.
- Playwright times one call; JMeter measures load.
- Choose checks by risk.

### Try it (10 minutes)

1. Take a public demo API with a protected endpoint (or any local practice API). Call it with no token and assert the refusal code.
2. Send a wrong-type value to a create endpoint and record what happens (code and message).
3. Time one call with `Date.now()` and print it three times.
4. Note any difference between what you expected and what the API did.

**You see:** the API's real behaviour; many demo APIs accept anything, so record that as a finding, not as a failure of your test.

## Project example

**REAL (resume):** NielsenIQ (Nov 2022 - present): "Load-tested 60+ APIs with JMeter (standard vs peak traffic, P90/P95); reported slow APIs, which were then optimized." Also CIP_LEGACY_AUTOMATION (Nov 2022 - Dec 2024): hybrid framework for legacy UI/API validation with Selenium Java, RestAssured, TestNG, Maven and Jenkins. And BASES_PLAYWRIGHT_AUTOMATION (Jan 2025 - present): Playwright TypeScript UI E2E framework with API-assisted data setup/cleanup, reusable fixtures, meaningful assertions, review gates for AI-assisted drafts, and CI-ready execution on Azure DevOps.

**How I would set this up (standard practice):** a role-by-endpoint authorization matrix test, a validation group per create/update endpoint, a sensitive-data check helper, and a separate JMeter plan for standard versus peak load, kept apart from the Playwright functional suite.

TODO(verify): the resume does not state which security, validation or error-quality checks were automated, or how JMeter was wired to CI. Removed from the old note: "In API validation, I don't stop at whether the endpoint returns 200..." as a past-practice claim, and the "FULL Creative interview" reference. State JMeter only as the resume does: 60+ APIs, standard vs peak, P90/P95, slow APIs reported and then optimized.
TODO(practice-project): replace the standard-practice example with the real practice project.

## Answer (say this)

> Non-functional API testing checks how well an API behaves, not only whether the happy path works. I choose checks by risk: authentication and authorization, meaning 401 without a valid token, 403 for the wrong role, and refusal of another user's resource; controlled 4xx errors instead of 500 for bad input, with useful messages and no stack traces; and a simple response-time guard. For load I use a load tool, and on my resume I load-tested 60+ APIs with JMeter, comparing standard and peak traffic with P90 and P95, and reported the slow ones. Playwright covers the functional and security checks in CI.

## Common interview Q&A

### Q1: What non-functional checks do you do for APIs?

Auth and authorization, error quality, input validation, sensitive-data leakage, response time, rate limiting where it exists, and schema stability. I pick by endpoint risk.

### Q2: If a numeric field receives a string, will it hit the server?

Usually yes: it reaches the gateway or server, and validation should reject it with a 4xx, typically 400. I check there is no 500, no silent wrong conversion, a useful message, and no bad data stored. Where validation lives (gateway, controller, service) can change the code.

### Q3: Is response time functional or non-functional?

Non-functional. The data can be correct and the response still unacceptable if it is too slow.

### Q4: What security checks belong in API automation?

Missing, invalid and expired tokens, wrong role, and access to another user's resource, plus sensitive-data checks. Deep penetration testing is specialist work.

### Q5: Can Playwright do load testing?

Not as a load tool. It can time one call as a guard. For many users I use JMeter, which is what my resume states for the 60+ API load tests.

### Q6: 401 or 403?

401 means not authenticated (missing, invalid or expired token). 403 means authenticated but not permitted.

### Q7: How would you test rate limiting?

Only if the API documents a limit. Send repeated requests with a dedicated account, in isolation, expect a 429 and check any `Retry-After` header.

## Weak areas to watch

- Saying only "status code and body".
- Promising 400 for every system; say "a controlled 4xx, typically 400".
- Ignoring error-body quality.
- Treating a single timed call as a load test.
- Expanding the JMeter claim beyond what the resume states.
- Confusing UI storage state with API token handling.

## Key takeaway

> **An API test is not complete with 200 and a JSON body: add authorization, validation, error quality and contract checks by risk, and use a load tool for load.**
