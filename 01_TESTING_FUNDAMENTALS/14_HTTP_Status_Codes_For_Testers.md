# HTTP Status Codes For Testers

## 1. What It Is

A status code is the three-digit number a server sends back to say what happened to a request.
The first digit tells you the family. The rest tells you the detail.

```
1xx  information   (almost never seen in API testing)
2xx  success       it worked
3xx  redirect      go somewhere else
4xx  client error  YOU sent something wrong
5xx  server error  WE broke
```

The one rule behind all of it: **4xx means the caller's fault, 5xx means the server's fault.**
A tester's job is to check the API picks the right one, because the right code tells the caller
what to do next.

## 2. Why It Matters In Interviews

- Status codes are the first thing asked in any API round. Fumbling 401 vs 403 is an instant signal.
- A weak answer lists numbers. A strong answer says **what the code tells the client to do**, and
  **what a tester asserts** for it.
- The senior point: a **wrong code is a real bug**, even when the body looks fine. A 200 with an
  error message inside, or a 500 for bad input, breaks every client that trusts the code.

## 3. Complete Topic Breakdown

### 2xx — Success

| Code | Name | Meaning | Typical use | What to assert |
|------|------|---------|-------------|----------------|
| 200 | OK | Worked, response has a body | GET, PUT, PATCH | Status, body, schema |
| 201 | Created | A new resource now exists | POST that creates | 201 (not 200), `Location` header or new id, then read it back |
| 202 | Accepted | Received, **not finished yet** (async) | Long jobs, queues | 202, then poll until the job is done |
| 204 | No Content | Worked, **no body** | DELETE, some PUT | 204 and an empty body |

### 3xx — Redirect

| Code | Name | Meaning | Note |
|------|------|---------|------|
| 301 | Moved Permanently | Resource has a new permanent URL | Browsers and clients cache it |
| 302 | Found | Temporary redirect | Not cached long-term |
| 303 | See Other | Go GET this other URL | Common after a form POST |
| 304 | Not Modified | "Your cached copy is still good" | Has **no body**. Comes from conditional requests (`ETag` / `If-None-Match`) |
| 307 | Temporary Redirect | Like 302, but **keeps the method** | A POST stays a POST |
| 308 | Permanent Redirect | Like 301, but **keeps the method** | A POST stays a POST |

`305` (Use Proxy) is deprecated and not used in practice. Don't spend time on it.

Where the redirect is visible depends on the tool: a browser follows redirects silently. In
Playwright's API client they are also **followed by default**, so a test sees only the final
response. To assert on the 301/302 itself, turn following off with `maxRedirects: 0`.

### 4xx — Client errors

| Code | Name | Meaning | What the client should do |
|------|------|---------|---------------------------|
| 400 | Bad Request | Malformed or invalid request | Fix the request. Body should say what is wrong |
| 401 | Unauthorized | **Not authenticated**: no token, bad token, expired token | Log in / refresh the token |
| 403 | Forbidden | **Authenticated, but not allowed** | Nothing. Logging in again won't help |
| 404 | Not Found | Resource doesn't exist | Check the URL or id |
| 405 | Method Not Allowed | URL exists, but not for this method (DELETE on a read-only URL) | Use an allowed method (`Allow` header lists them) |
| 409 | Conflict | Clashes with current state: duplicate, edit conflict | Resolve the conflict, then retry |
| 415 | Unsupported Media Type | Wrong `Content-Type` | Send JSON as JSON |
| 422 | Unprocessable Content | Well-formed, but fails business rules | Fix the values. Some APIs use 400 for this, so know which your API uses |
| 429 | Too Many Requests | Rate limit hit | Wait, then retry (`Retry-After` header) |

The name "401 Unauthorized" is misleading. It really means *unauthenticated*. Remember it as:

> **401 = "who are you?"   403 = "I know who you are, and the answer is no."**

### 5xx — Server errors

| Code | Name | Meaning | Where to look |
|------|------|---------|---------------|
| 500 | Internal Server Error | Unhandled exception in the app | **Always a bug.** Check logs |
| 501 | Not Implemented | Server doesn't support this feature | Rare |
| 502 | Bad Gateway | The gateway/proxy got a **bad response** from the service behind it | Upstream crashed or returned garbage |
| 503 | Service Unavailable | Down, overloaded, or mid-deploy | Often temporary. `Retry-After` may be sent |
| 504 | Gateway Timeout | The gateway **timed out waiting** for the service behind it | Upstream too slow or hung |

Quick way to separate the three gateway-style ones: **502 = got a bad answer, 503 = not
available, 504 = no answer in time.**

### Designs where the "right" code is a choice

| Situation | Option A | Option B | Trade-off |
|-----------|----------|----------|-----------|
| User requests **another user's** record | 403 | 404 | 404 hides that the record exists (safer against probing). 403 is clearer for debugging |
| Validation failure | 400 | 422 | Both are valid. Be consistent and test the one your API chose |
| DELETE on an already-deleted item | 204 | 404 | Both acceptable. A **500 is not** |

## 4. Manual Testing Angle

- Watch the **Network tab** in DevTools: every UI action shows its request and status code. A UI that
  looks fine can still be hiding a 4xx or 5xx behind a retry.
- In Postman, check the code first, then the body. Try each negative case on purpose:
  no token → 401, wrong role → 403, bad id → 404, bad payload → 400/422, duplicate → 409.
- Read the **error message** too. "Something went wrong" for a 400 is a usability bug. It should
  say which field is wrong.
- Never leave a 500 unreported. Bad input that causes a 500 is a defect even if the screen
  handles it politely.

## 5. Automation Angle

**Which level:** API. Status codes are cheap and fast to check there, and the UI can't see most of them.

**Playwright syntax:**

```typescript
const res = await request.post('/api/users', { data });

expect(res.status()).toBe(201);        // exact code: use this when the code matters
expect(res.ok()).toBeTruthy();         // any 2xx: too loose when you expected 201
await expect(res).toBeOK();            // same, any 2xx
```

- Use the **exact status**, not `toBeOK()`, when the specific code is part of the contract. A create
  that returns 200 instead of 201 passes `toBeOK()` but is still a bug.
- By default the API client **does not throw** on 4xx/5xx. You get the response back. That is what
  you want for negative tests, and `failOnStatusCode: true` is what you want in setup calls, so a
  broken setup fails the test right there.

```typescript
// Negative test: expect the error
const res = await request.post('/api/users', { data: { email: 'not-an-email' } });
expect(res.status()).toBe(400);
expect((await res.json()).message).toContain('email');

// Redirect itself: don't follow it
const r = await request.get('/old-path', { maxRedirects: 0 });
expect(r.status()).toBe(301);
expect(r.headers()['location']).toBe('/new-path');
```

**UI tests and error states:** to see how the UI behaves on a 500 or 429, mock that response with
`page.route()` and `route.fulfill({ status: 500 })`. You can't trigger it on demand from the real
backend (see the Network Mocking note).

**Retries:** which codes are safe to retry in test or framework code?

| Retry | Don't retry |
|-------|-------------|
| 502, 503, 504 (server hiccup, deploy in progress) | 400, 401, 403, 404, 422 (the request is wrong, retrying won't fix it) |
| 429 (after waiting) | 500 (usually a real bug; retrying hides it) |
| 401 only to **refresh the token once** | |

## 6. Exact Surface To Remember

```
status():        the number
ok():            true for 200-299
statusText():    "Created", "Not Found"
headers():       Location (201/3xx), Retry-After (429/503), Allow (405), WWW-Authenticate (401)
maxRedirects: 0  see the 3xx itself
failOnStatusCode: true   throw on non-2xx/3xx
```

**One-line summary of each family:** 2xx worked, 3xx go elsewhere, 4xx you're wrong, 5xx we're wrong.

## 7. Real Project Example

- **BASES_PLAYWRIGHT:** UI tests use API calls for setup and cleanup. A setup call that creates test
  data should assert the exact success code and **fail the test loudly** if it doesn't get it. A
  broken setup returning 4xx/5xx that the test ignores produces a confusing failure much later in
  the UI steps. The related gotcha is in the API Request Context note: using the isolated `request`
  fixture without login gives a **401** that looks like a product auth bug but is a test setup bug.
- **CIP_LEGACY:** RestAssured API tests assert status first, then body and schema. The negative
  paths (missing token, wrong role, bad input) are where the codes matter most.

## 8. Common Mistakes / Weak Areas

❌ **Treating 401 and 403 as the same.** → 401 is who-are-you, 403 is not-allowed.

❌ **Asserting only `toBeOK()`.** → A 200 where 201 was expected passes it. Assert the exact code.

❌ **A 200 response with `{ "error": ... }` in the body.** → This is a design bug. Clients that
trust the status code think it worked.

❌ **Accepting a 500 for bad input.** → Bad input must give a 4xx. A 5xx means the server crashed.

❌ **Retrying on every failure.** → Retrying a 4xx just repeats the same mistake. Retrying a 500 hides a bug.

❌ **Memorizing numbers without the "what should the client do" part.** → The behavior is the answer.

❌ **Expecting to see a 301/302 in a Playwright API test.** → Redirects are followed by default. Use `maxRedirects: 0`.

## 9. 30-Second Answer

> "Status codes tell the caller what happened and what to do next. 2xx is success: 201 for a
> create, 204 for a delete with no body. 3xx is a redirect. 4xx means the client sent something
> wrong: 400 for bad input, 401 when you're not logged in, 403 when you're logged in but not allowed,
> 404 for not found, 429 for rate limiting. 5xx means the server broke, and bad input should never
> cause one. In tests I assert the exact code first, then the body, and I always cover the negative paths."

## 10. 2-Minute Answer

> "I think of them in two groups: the client's fault and the server's fault.
>
> On the success side, the exact code matters. A create should return 201, not 200. A delete
> usually returns 204 with no body. And 202 means the server accepted the work but hasn't finished,
> so the test has to poll instead of assuming it's done.
>
> For client errors, the pair people mix up is 401 and 403. 401 means the server doesn't know who
> you are: no token, a bad one, or an expired one. Logging in again fixes it. 403 means it knows
> who you are and the answer is no, so logging in again doesn't help. I test both separately: no
> token must give 401, a valid token with the wrong role must give 403. 400 and 422 are both used
> for validation errors, and I just make sure my API is consistent. 404 for a missing resource,
> 409 for a conflict like a duplicate, and 429 for rate limiting.
>
> For server errors, 500 is always a bug to report. The gateway ones tell you where to look:
> 502 is a bad answer from the service behind, 503 is unavailable or mid-deploy, 504 is a timeout.
> Those three are safe to retry. A 500 or a 4xx is not.
>
> In Playwright I assert the exact `status()`, not just `toBeOK()`, because a 200 where I expected
> a 201 is still a bug. And for setup calls I fail the test right there if the status is wrong,
> so I don't chase a confusing UI failure later."

## 11. Interview Q&A

### Q1: "401 vs 403?"

**A:** "401 means not authenticated: the server doesn't know who you are. Missing, invalid, or
expired token. 403 means authenticated but not allowed: it knows who you are, and you don't have
permission. The test difference: no token should give 401, a valid token with the wrong role should give 403."

### Q2: "400 vs 422?"

**A:** "400 is for a request that's malformed or invalid. 422 is for one that's well-formed but
breaks a business rule. In practice a lot of APIs use 400 for both. What I check is that the API is
consistent and that the error body says which field is wrong."

### Q3: "A user requests someone else's record. 403 or 404?"

**A:** "Either can be right. 404 hides that the record exists, which is safer against someone
guessing ids. 403 is clearer for debugging. What must never happen is a 200 with the other
person's data. That's an IDOR bug, and I test for it."

### Q4: "What's the difference between 502, 503, and 504?"

**A:** "All three are the gateway or server side. 502 means the gateway got a bad response from the
service behind it. 503 means the service is unavailable, often overloaded or mid-deploy. 504 means the
gateway waited and got no answer in time. In CI, a burst of 502 or 503 during a deploy usually
means the environment isn't ready, not that the product is broken."

### Q5: "What does 304 mean?"

**A:** "Not Modified. The client sent a conditional request with an ETag or last-modified time, and
the server is saying the cached copy is still good, so it sends no body. It's about caching, not an error."

### Q6: "301 vs 302?"

**A:** "301 is a permanent move, so clients and browsers cache it. 302 is temporary. 307 and 308 are
the same two ideas, but they keep the HTTP method, so a POST stays a POST. In a Playwright API test
redirects are followed by default, so to assert the redirect itself I set `maxRedirects: 0`."

### Q7: "The API returns 200 but the body says the request failed. Is that a bug?"

**A:** "Yes. Anything that trusts the status code, like a client, a retry layer, or monitoring, will
think it succeeded. The error should be a 4xx or 5xx. I'd report it as a defect."

### Q8: "Which failures would you retry in a test framework?"

**A:** "Gateway and availability errors: 502, 503, 504, and 429 after waiting. And a 401 once, to
refresh an expired token. I wouldn't retry other 4xx, because the request itself is wrong, and I wouldn't
retry a 500 blindly, because that hides a real bug."

### Q9: "201 vs 200 for a create, does it really matter?"

**A:** "Yes. 201 says a new resource was created, and it usually comes with a Location header or the
new id. A client or contract might depend on it. I assert the exact code, not just 'any 2xx'."

## 12. Quick Revision Points

- 1xx info · **2xx worked · 3xx go elsewhere · 4xx you're wrong · 5xx we're wrong**
- **201** create · **204** delete/no body · **202** async, poll
- **401 = who are you? · 403 = I know you, no.**
- **404** missing · **409** conflict · **400/422** validation · **429** rate limit (wait, `Retry-After`)
- **500** always a bug · **502** bad answer · **503** unavailable/deploying · **504** timed out
- **304** cached copy is fine, no body · **301** permanent · **302** temporary · 307/308 keep the method
- Assert the **exact** code, then body, then schema. Cover the negatives.
- Bad input must never return 5xx. A 200 with an error body is a bug.

> **One line that must land:** "A wrong status code is a real bug, because every client, retry
> layer, and monitor trusts the code before it reads the body."

**Recall drill:** read, close, then say out loud: 401 vs 403 in one sentence, then 502/503/504 in one
sentence, then which codes you would and wouldn't retry.
