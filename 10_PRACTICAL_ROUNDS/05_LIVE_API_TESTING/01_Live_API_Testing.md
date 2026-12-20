# Live API Testing: Drills

Set a 20-minute timer per drill. Say the "Say first" part aloud, write the TypeScript version, then the Java version, then compare with the solution below. All drills use a placeholder `/api/users` resource (TODO(verify): pick the practice API, for example a public demo API with create/read/update/delete and token auth, and adjust paths, status codes and field names to match it).

Setup assumed: `playwright.config.ts` has `use: { baseURL: process.env.API_URL }` where the value is the origin only (for example `http://localhost:3000`), and the token comes from `process.env.API_TOKEN`. Java uses TestNG + RestAssured + Hamcrest.

## The approach

1. Get the contract: method, path, auth, required and optional fields, response shape, status codes. Ask for an example response.
2. Say what you will validate: status code, body values, schema, headers, then negative paths.
3. Test the lifecycle, not isolated calls: create, read back, update, read back, delete, confirm 404.
4. Create your own data per test and clean it up; never depend on seed rows.
5. After a write, prove it persisted with a read (or a DB query if you have access), not just the response of the write.

## HTTP semantics they probe

| Method | Safe | Idempotent | Typical success | Typical errors |
|--------|:----:|:----------:|-----------------|----------------|
| GET | Yes | Yes | 200 | 401, 403, 404 |
| POST (create) | No | No (each call can create another record) | 201 + body (sometimes `Location` header) | 400/422 bad input, 409 duplicate |
| PUT (replace) | No | Yes | 200 or 204 | 400/422, 404 |
| PATCH (partial update) | No | Not guaranteed (depends on the operation) | 200 | 400/422, 404 |
| DELETE | No | Yes (state ends the same) | 204 or 200 | 404 on the second call, or 204 again |

- **401 vs 403:** 401 = not authenticated (missing or invalid token). 403 = authenticated, not allowed.
- **400 vs 422:** 400 = malformed request (bad JSON). 422 = well-formed but invalid data. Many APIs use 400 for both; assert what the contract says.
- **404 vs 400:** unknown id is 404; a non-numeric id where a number is required is often 400.
- Other codes to know: 204 no body, 409 conflict, 429 rate limited, 500 server error. See [HTTP Methods](../../02_PLAYWRIGHT/03_API_TESTING/02_HTTP_Methods.md).

## Java setup used in every drill

```java
import io.restassured.RestAssured;
import org.testng.annotations.BeforeClass;

public abstract class ApiBase {
    protected static final String TOKEN = System.getenv().getOrDefault("API_TOKEN", "change-me");

    @BeforeClass
    public void configure() {
        RestAssured.baseURI = System.getProperty("apiUrl", "http://localhost:3000");
    }
}
```

**Does:** sets the base URI once per class and reads the token from the environment. **You see:** nothing by itself; each drill class extends it.
---

## Drills

### Drill 1: Create and read back

**Task:** "POST creates a user. Test it."

**Say first:**
- POST with valid body returns 201 and the created user (name, email, a new `id`).
- Body values match what I sent; `id` is present and server-generated.
- Content-Type is JSON.
- Read it back with GET by id and compare, to prove it persisted.
- Cleanup: delete the user I created.

**TypeScript (Playwright APIRequestContext):**

```typescript
import { test, expect } from '@playwright/test';

const auth = { Authorization: `Bearer ${process.env.API_TOKEN}` };

test('POST /api/users creates a user and it can be read back', async ({ request }) => {
  const payload = { name: 'Alex', email: `alex+${Date.now()}@example.com` };

  const created = await request.post('/api/users', { data: payload, headers: auth });
  expect(created.status()).toBe(201);
  expect(created.headers()['content-type']).toContain('application/json');

  const body = await created.json();
  expect(body).toMatchObject(payload);
  expect(body.id).toBeDefined();

  const fetched = await request.get(`/api/users/${body.id}`, { headers: auth });
  expect(fetched.status()).toBe(200);
  expect(await fetched.json()).toMatchObject({ id: body.id, ...payload });

  // cleanup
  const removed = await request.delete(`/api/users/${body.id}`, { headers: auth });
  expect(removed.status()).toBe(204);                      // TODO(verify): 200 or 204
});
```

**Does:** sends a JSON body (an object in `data` is serialized and the content type is set to JSON), asserts status 201, checks the header (Playwright lowercases header names), asserts the sent fields are in the body with `toMatchObject` (extra fields from the server do not break it), then reads the record back and cleans up. Every call is awaited, including `.json()`. **You see:** one passing test when the API follows the contract. If the API returns 200 instead of 201, the first `expect` fails with "Expected: 201, Received: 200", pointing at the contract mismatch. Reusing a fixed email would fail the second run with a 409.

**Java (RestAssured):**

```java
import static io.restassured.RestAssured.given;
import static org.hamcrest.Matchers.containsString;
import static org.hamcrest.Matchers.equalTo;
import static org.hamcrest.Matchers.notNullValue;

import io.restassured.http.ContentType;
import java.util.Map;
import org.testng.annotations.Test;

public class CreateUserTest extends ApiBase {

    @Test
    public void createUserThenReadItBack() {
        String email = "alex+" + System.currentTimeMillis() + "@example.com";
        Map<String, Object> payload = Map.of("name", "Alex", "email", email);

        Object id = given()
                .auth().oauth2(TOKEN)
                .contentType(ContentType.JSON)
                .body(payload)
            .when()
                .post("/api/users")
            .then()
                .statusCode(201)
                .header("Content-Type", containsString("application/json"))
                .body("name", equalTo("Alex"))
                .body("email", equalTo(email))
                .body("id", notNullValue())
                .extract().path("id");

        given()
                .auth().oauth2(TOKEN)
            .when()
                .get("/api/users/{id}", id)
            .then()
                .statusCode(200)
                .body("email", equalTo(email));

        given()
                .auth().oauth2(TOKEN)
            .when()
                .delete("/api/users/{id}", id)
            .then()
                .statusCode(204);                            // TODO(verify): 200 or 204
    }
}
```

**Does:** `given()` sets the request (bearer token via `.auth().oauth2`, JSON content type, body from a `Map` that Jackson serializes), `when()` sends it, `then()` asserts. `extract().path("id")` pulls the id out of the same response; assigning to `Object` avoids a cast error whether the id is a number or a string. The path param `{id}` is filled by the trailing argument. **You see:** one passing test. If the Jackson library is missing from the classpath, serializing the `Map` fails with an error saying it cannot find an object mapper; add `jackson-databind`.

**What they check:**
- Status and body and header, not status alone.
- A read-back after the write.
- Unique data, cleanup at the end.
- `toMatchObject` / partial matchers instead of exact equality.

**Common mistakes:**
- Fixed email, so the second run returns 409.
- Forgetting `await` on `.json()` (you assert on a Promise and the test passes or fails for the wrong reason).
- Asserting only `status == 201`.
- RestAssured: placing `.body(...)` inside `then()` for the request, or calling `.statusCode()` before `.when()`.

---

### Drill 2: Update and delete lifecycle

**Task:** "Test PUT, PATCH and DELETE for users."

**Say first:**
- Create my own user first (never edit a seed user).
- PUT replaces: send the full object, read it back, values changed.
- PATCH changes one field, the others stay untouched.
- DELETE returns 204, then GET returns 404.
- Second DELETE: assert what the contract says (404 or 204); it must not be a 500.
- Skip: concurrency (two writers) as a separate topic, mention it.

**TypeScript (Playwright APIRequestContext):**

```typescript
import { test, expect } from '@playwright/test';

const auth = { Authorization: `Bearer ${process.env.API_TOKEN}` };

test('update and delete lifecycle', async ({ request }) => {
  let id: string | number;

  await test.step('create', async () => {
    const res = await request.post('/api/users', {
      data: { name: 'Alex', email: `alex+${Date.now()}@example.com` },
      headers: auth,
    });
    expect(res.status()).toBe(201);
    id = (await res.json()).id;
  });

  await test.step('PUT replaces the resource', async () => {
    const newEmail = `alex.updated+${Date.now()}@example.com`;
    const put = await request.put(`/api/users/${id}`, {
      data: { name: 'Alex Updated', email: newEmail },
      headers: auth,
    });
    expect(put.status()).toBe(200);

    const read = await request.get(`/api/users/${id}`, { headers: auth });
    expect(await read.json()).toMatchObject({ name: 'Alex Updated', email: newEmail });
  });

  await test.step('PATCH changes one field only', async () => {
    const patch = await request.patch(`/api/users/${id}`, {
      data: { name: 'Alex Patched' },
      headers: auth,
    });
    expect(patch.status()).toBe(200);

    const read = await (await request.get(`/api/users/${id}`, { headers: auth })).json();
    expect(read.name).toBe('Alex Patched');
    expect(read.email).toContain('alex.updated');          // untouched by PATCH
  });

  await test.step('DELETE removes it, then GET is 404', async () => {
    const del = await request.delete(`/api/users/${id}`, { headers: auth });
    expect(del.status()).toBe(204);                        // TODO(verify): 200 or 204

    const gone = await request.get(`/api/users/${id}`, { headers: auth });
    expect(gone.status()).toBe(404);

    const again = await request.delete(`/api/users/${id}`, { headers: auth });
    expect([204, 404]).toContain(again.status());          // TODO(verify): contract for repeat delete
  });
});
```

**Does:** `test.step` groups the stages in the report. `id` is assigned inside the first step and used later; TypeScript accepts this because the steps are `await`ed in order inside one function. PATCH is verified by reading back and checking the untouched field. The repeated DELETE accepts only the two codes the contract allows, so a 500 would fail. **You see:** one passing test with four steps in the report. If PUT silently ignores the body (returns 200 but nothing changes), the read-back assertion is the one that fails, which is the reason to read back.

**Java (RestAssured):**

```java
import static io.restassured.RestAssured.given;
import static org.hamcrest.Matchers.anyOf;
import static org.hamcrest.Matchers.containsString;
import static org.hamcrest.Matchers.equalTo;
import static org.hamcrest.Matchers.is;

import io.restassured.http.ContentType;
import java.util.Map;
import org.testng.annotations.Test;

public class UserLifecycleTest extends ApiBase {

    @Test
    public void updateAndDeleteLifecycle() {
        Object id = given()
                .auth().oauth2(TOKEN).contentType(ContentType.JSON)
                .body(Map.of("name", "Alex", "email", "alex+" + System.currentTimeMillis() + "@example.com"))
            .when().post("/api/users")
            .then().statusCode(201)
                .extract().path("id");

        String newEmail = "alex.updated+" + System.currentTimeMillis() + "@example.com";
        given()
                .auth().oauth2(TOKEN).contentType(ContentType.JSON)
                .body(Map.of("name", "Alex Updated", "email", newEmail))
            .when().put("/api/users/{id}", id)
            .then().statusCode(200);

        given()
                .auth().oauth2(TOKEN).contentType(ContentType.JSON)
                .body(Map.of("name", "Alex Patched"))
            .when().patch("/api/users/{id}", id)
            .then().statusCode(200);

        given().auth().oauth2(TOKEN)
            .when().get("/api/users/{id}", id)
            .then().statusCode(200)
                .body("name", equalTo("Alex Patched"))
                .body("email", containsString("alex.updated"));

        given().auth().oauth2(TOKEN)
            .when().delete("/api/users/{id}", id)
            .then().statusCode(204);                       // TODO(verify): 200 or 204

        given().auth().oauth2(TOKEN)
            .when().get("/api/users/{id}", id)
            .then().statusCode(404);

        given().auth().oauth2(TOKEN)
            .when().delete("/api/users/{id}", id)
            .then().statusCode(anyOf(is(204), is(404)));   // TODO(verify)
    }
}
```

**Does:** the same lifecycle in RestAssured: create (keep the id), PUT, PATCH, read back and assert both fields, DELETE, GET returns 404, repeat DELETE accepts 204 or 404 via `anyOf(is(..), is(..))`. Each chain starts with `given()` and ends with `then()`. **You see:** one passing test. If PUT is not supported the first `.statusCode(200)` fails showing the actual status, for example 405.

**What they check:**
- Whole lifecycle in order, with state verified between steps.
- PATCH only touches what you sent.
- Repeat DELETE handled according to the contract (idempotency).
- The test creates and destroys its own data.

**Common mistakes:**
- Updating a seed record that other tests read.
- Not verifying PATCH left other fields alone.
- Asserting only the PUT response and never reading back.
- Saying "PATCH is idempotent": it is not guaranteed; it depends on the operation.

---

### Drill 3: Authentication and authorization

**Task:** "The API needs a bearer token. What do you test?"

**Say first:**
- No `Authorization` header: 401.
- Garbage or expired token: 401.
- Valid token but a role that is not allowed (for example normal user on an admin endpoint): 403.
- Token is not echoed anywhere in the response body or error message.
- Suite design: get the token once in setup and reuse it, refresh on 401. See [API Auth and Token Management](../../02_PLAYWRIGHT/03_API_TESTING/05_API_Auth_Token_Management.md).

**TypeScript (Playwright APIRequestContext):**

```typescript
import { test, expect } from '@playwright/test';

test.describe('auth', () => {
  test('no token is rejected with 401', async ({ request }) => {
    const res = await request.get('/api/users');
    expect(res.status()).toBe(401);
  });

  test('invalid token is rejected with 401', async ({ request }) => {
    const res = await request.get('/api/users', {
      headers: { Authorization: 'Bearer not-a-real-token' },
    });
    expect(res.status()).toBe(401);
  });

  test('valid token with the wrong role gets 403', async ({ request }) => {
    const res = await request.delete('/api/admin/users/1', {          // TODO(verify): real admin-only endpoint
      headers: { Authorization: `Bearer ${process.env.API_USER_TOKEN}` },   // non-admin token
    });
    expect(res.status()).toBe(403);
  });

  test('valid token is accepted', async ({ request }) => {
    const res = await request.get('/api/users', {
      headers: { Authorization: `Bearer ${process.env.API_TOKEN}` },
    });
    expect(res.ok()).toBeTruthy();
  });
});
```

**Does:** the `request` fixture sends no auth unless a header is passed, so the first test is a true "no token" call. `res.ok()` is true for any 2xx. The 403 test needs a second, non-admin token from env. **You see:** four passing tests, or a failing 403 test if your token is actually an admin or the API returns 401/404 to hide the endpoint, which is itself a contract question to raise. If the config used `extraHTTPHeaders` with the token, the first two tests would be sending a token and the "no token" test would be wrong; that is why the header is passed per call here.

**Java (RestAssured):**

```java
import static io.restassured.RestAssured.given;

import org.testng.annotations.Test;

public class AuthTest extends ApiBase {

    @Test
    public void noTokenIs401() {
        given()
            .when().get("/api/users")
            .then().statusCode(401);
    }

    @Test
    public void invalidTokenIs401() {
        given().auth().oauth2("not-a-real-token")
            .when().get("/api/users")
            .then().statusCode(401);
    }

    @Test
    public void wrongRoleIs403() {
        String userToken = System.getenv("API_USER_TOKEN");          // non-admin token
        given().auth().oauth2(userToken)
            .when().delete("/api/admin/users/1")                      // TODO(verify): real admin-only endpoint
            .then().statusCode(403);
    }

    @Test
    public void validTokenIsAccepted() {
        given().auth().oauth2(TOKEN)
            .when().get("/api/users")
            .then().statusCode(200);
    }
}
```

**Does:** four small tests, one reason each. `.auth().oauth2(...)` adds `Authorization: Bearer ...`. **You see:** four passing tests. If `API_USER_TOKEN` is not set, `oauth2(null)` makes the 403 test fail or behave like the no-token case; fail fast by reading the env var and asserting it is not null first.

**What they check:**
- 401 vs 403, said correctly and tested separately.
- You do not embed a real token in the code.
- Token handled once for the suite, not per request.

**Common mistakes:**
- Mixing up 401 and 403.
- Hardcoding the token in the test file.
- Setting the token globally with `extraHTTPHeaders` and then trying to test "no token" with the same fixture.
- Testing only that a valid token works.

---

### Drill 4: Validation and negative cases

**Task:** "Test what happens when the input is wrong."

**Say first:**
- Missing required field (no `email`): 400 or 422, an error message that names the field.
- Wrong type (`name` as a number): 400 or 422.
- Invalid email format.
- Unknown id on GET: 404.
- Malformed JSON body: 400.
- Boundaries: empty string, very long name, a name with unicode and an apostrophe.
- Each negative asserts that nothing was created.

**TypeScript (Playwright APIRequestContext):**

```typescript
import { test, expect } from '@playwright/test';

const auth = { Authorization: `Bearer ${process.env.API_TOKEN}` };

const invalidPayloads = [
  { label: 'missing email', data: { name: 'Alex' } },
  { label: 'name has the wrong type', data: { name: 12345, email: 'user@example.com' } },
  { label: 'invalid email format', data: { name: 'Alex', email: 'not-an-email' } },
  { label: 'empty name', data: { name: '', email: 'user@example.com' } },
];

for (const { label, data } of invalidPayloads) {
  test(`POST rejects: ${label}`, async ({ request }) => {
    const res = await request.post('/api/users', { data, headers: auth });
    expect([400, 422]).toContain(res.status());                     // TODO(verify): contract says 400 or 422
    const body = await res.json();
    expect(JSON.stringify(body).toLowerCase()).toMatch(/name|email/);   // error mentions the field
  });
}

test('GET unknown id returns 404', async ({ request }) => {
  const res = await request.get('/api/users/999999999', { headers: auth });
  expect(res.status()).toBe(404);
});

test('malformed JSON returns 400', async ({ request }) => {
  const res = await request.post('/api/users', {
    data: '{"name": "Alex", ',                                      // broken JSON, sent as a raw string
    headers: { ...auth, 'Content-Type': 'application/json' },
  });
  expect(res.status()).toBe(400);
});
```

**Does:** the `for` loop registers one test per bad payload at file load, so a failure names the case. A string in `data` is sent as-is, and the explicit `Content-Type` tells the server to parse it as JSON, so the server sees broken JSON. `toContain(res.status())` accepts only the two documented codes (not any 4xx). The error-body check asserts the message points at the field, not only that something failed. **You see:** 4 + 1 + 1 = 6 tests. If the API returns 200 for an invalid payload, that test fails with the received status, which is a real bug to report. TODO(verify): whether the practice API returns JSON error bodies; if not, `res.json()` throws and you should read `res.text()`.

**Java (RestAssured):**

```java
import static io.restassured.RestAssured.given;
import static org.hamcrest.Matchers.anyOf;
import static org.hamcrest.Matchers.is;

import io.restassured.http.ContentType;
import java.util.Map;
import org.testng.annotations.DataProvider;
import org.testng.annotations.Test;

public class ValidationTest extends ApiBase {

    @DataProvider(name = "invalidPayloads")
    public Object[][] invalidPayloads() {
        return new Object[][] {
            { Map.of("name", "Alex") },                                     // missing email
            { Map.of("name", 12345, "email", "user@example.com") },         // wrong type
            { Map.of("name", "Alex", "email", "not-an-email") },            // invalid format
            { Map.of("name", "", "email", "user@example.com") },            // empty name
        };
    }

    @Test(dataProvider = "invalidPayloads")
    public void postRejectsInvalidPayload(Map<String, Object> payload) {
        given().auth().oauth2(TOKEN).contentType(ContentType.JSON).body(payload)
            .when().post("/api/users")
            .then().statusCode(anyOf(is(400), is(422)));                    // TODO(verify)
    }

    @Test
    public void unknownIdIs404() {
        given().auth().oauth2(TOKEN)
            .when().get("/api/users/{id}", 999999999)
            .then().statusCode(404);
    }

    @Test
    public void malformedJsonIs400() {
        given().auth().oauth2(TOKEN).contentType(ContentType.JSON)
                .body("{\"name\": \"Alex\", ")
            .when().post("/api/users")
            .then().statusCode(400);
    }
}
```

**Does:** the data provider hands each payload to one test method. The rows mix value types (a number and strings); generics are erased at runtime, so TestNG passes each row to the `Map<String, Object>` parameter by reflection without complaint. A `String` body with JSON content type is sent unchanged. **You see:** 4 + 2 = 6 executions. If your IDE flags the mixed-type `Map.of(...)` rows, build that row as `Map<String, Object> m = new HashMap<>();` instead.

**What they check:**
- You list negatives without being asked.
- You assert the exact documented code, not "any 4xx".
- You check the error message names the problem field.
- You know that a negative test should leave no data behind.

**Common mistakes:**
- `expect(res.status()).toBeGreaterThanOrEqual(400)` (a 500 passes).
- Only testing one invalid case.
- Never asserting the error body, so the message could be useless to a client.
- Hitting a real id 1 for the 404 test; use an id that cannot exist.

---

### Drill 5: Response schema and headers

**Task:** "The list endpoint returns users. How do you make sure the contract does not drift?"

**Say first:**
- Value asserts catch wrong values; schema asserts catch a field removed or changed type.
- Check required fields and types on one item and on the list wrapper.
- Check headers: `content-type`, and pagination or cache headers if documented.
- Check the list: count within the page size, ids unique.
- Tool choice: a JSON-schema validator or exact-structure matchers; I do not need a library to show the idea.

**TypeScript (Playwright APIRequestContext):**

```typescript
import { test, expect } from '@playwright/test';

const auth = { Authorization: `Bearer ${process.env.API_TOKEN}` };

test('GET /api/users matches the contract', async ({ request }) => {
  const res = await request.get('/api/users?limit=5', { headers: auth });
  expect(res.status()).toBe(200);
  expect(res.headers()['content-type']).toContain('application/json');

  const body = await res.json();
  expect(Array.isArray(body)).toBe(true);                          // TODO(verify): or body.data for a wrapper
  expect(body.length).toBeLessThanOrEqual(5);

  for (const user of body) {
    // toEqual with asymmetric matchers: exact keys (extra or missing key fails) and types
    expect(user).toEqual({
      id: expect.anything(),
      name: expect.any(String),
      email: expect.stringMatching(/^[^@\s]+@[^@\s]+$/),
      createdAt: expect.any(String),                               // TODO(verify): real field names
    });
  }

  const ids = body.map((u: { id: unknown }) => u.id);
  expect(new Set(ids).size).toBe(ids.length);                      // ids unique
});
```

**Does:** reads the list once, loops over every item and compares its exact shape: `toEqual` with `expect.any(String)` and `expect.stringMatching` fails if a key is missing, an extra key appears, or a type changes. The `Set` size check proves ids are unique. This is deliberately strict; for fields you do not care about, use `toMatchObject` instead. **You see:** one passing test, or a diff that names the offending key and value when the contract drifts. A JSON-schema validator such as Ajv does the same job from a schema file (TODO(verify): add it only after you have used it for real; it is not on the resume yet).

**Java (RestAssured):**

```java
import static io.restassured.RestAssured.given;
import static io.restassured.module.jsv.JsonSchemaValidator.matchesJsonSchemaInClasspath;
import static org.hamcrest.Matchers.containsString;
import static org.hamcrest.Matchers.lessThanOrEqualTo;

import org.testng.annotations.Test;

public class SchemaTest extends ApiBase {

    @Test
    public void userListMatchesSchema() {
        given().auth().oauth2(TOKEN).queryParam("limit", 5)
            .when().get("/api/users")
            .then()
                .statusCode(200)
                .header("Content-Type", containsString("application/json"))
                .body("size()", lessThanOrEqualTo(5))
                .body(matchesJsonSchemaInClasspath("schemas/user-list.json"));
    }
}
```

Schema file `src/test/resources/schemas/user-list.json`:

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "required": ["id", "name", "email", "createdAt"],
    "properties": {
      "name": { "type": "string" },
      "email": { "type": "string" },
      "createdAt": { "type": "string" }
    },
    "additionalProperties": true
  }
}
```

**Does:** `size()` is a Groovy path function on the root array. `matchesJsonSchemaInClasspath` loads the schema from `src/test/resources` and validates the whole response. It needs the `io.restassured:json-schema-validator` dependency in addition to `rest-assured`. `required` is what fails when a field disappears; `additionalProperties: true` allows new fields, matching the "do not break on additions" rule. **You see:** one passing test. If the dependency is missing the static import does not compile. A failure message lists the schema path that was violated.

**What they check:**
- You separate value checks from structure checks.
- You know why exact matching on extra fields is a tradeoff (strict for contract tests, loose for functional tests).
- Headers are covered.

**Common mistakes:**
- Comparing the whole body with a hardcoded expected JSON; any new field or reordered list breaks it.
- A schema with no `required` list: it passes even when fields vanish.
- Validating only the first item of the list.
- Forgetting the extra RestAssured module for schema validation.

---

## If they ask you to level up

- **API client layer:** wrap calls in a small `UsersApi` class so tests read as intent. See [APIRequestContext](../../02_PLAYWRIGHT/03_API_TESTING/01_APIRequestContext.md).
- **Token once per suite:** log in in a setup project, share the token. See [API Auth and Token Management](../../02_PLAYWRIGHT/03_API_TESTING/05_API_Auth_Token_Management.md).
- **Assertions:** [Response Validation](../../02_PLAYWRIGHT/03_API_TESTING/03_Response_Validation.md).
- **Non-functional:** response-time budgets, rate limits. See [API Non-Functional Testing](../../02_PLAYWRIGHT/03_API_TESTING/04_API_Non_Functional_Testing.md).
- **RestAssured side:** [RestAssured Basics](../../03_SELENIUM_JAVA/04_RESTASSURED_API/01_RestAssured_Basics.md), [POJO Serialization](../../03_SELENIUM_JAVA/04_RESTASSURED_API/02_POJO_Serialization.md), [Auth and Validation](../../03_SELENIUM_JAVA/04_RESTASSURED_API/03_Auth_And_Validation.md).
- **Persistence check:** if you have DB access, query the table after the POST; say so as an extra, do not claim it unless you can do it live.
