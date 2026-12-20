# Generics: Reusable, Type-Safe Framework Code

## What it is

A generic is a function, class or type with a **type placeholder** (usually `T`) that is filled in when it is used. It lets one piece of code work with many types while keeping the exact type information, instead of falling back to `any`.

It solves reuse without losing types. In a Playwright framework it sits in the helper layer: a typed API client, a data-factory generator, a retry helper, and the `test.extend<Fixtures>()` call itself.

## Why it matters

Generics are where candidates most often reach for `any`. Interviewers use them to see whether you write reusable framework code or only test scripts.

- **Weak answer:** "Generics let you use any type." (That is `any`.)
- **Strong SDET answer adds:** the typed `get<T>` API client, constraints with `extends`, generic factories with `Partial<T>`, the point that `as T` on a response is an assertion and not validation (types are erased at runtime), and when not to use generics because readability matters more.

## Topic breakdown

### How it works, in plain words

Think of `T` as a variable for a type. In `function first<T>(items: T[]): T`, the compiler looks at the argument you pass, for example `User[]`, decides `T` is `User`, and gives you back a `User`. You usually do not write `T` at the call site; it is inferred. Sometimes you must write it, as in `api.get<User>(url)`, because nothing in the arguments tells the compiler what the server will send back. An unconstrained `T` can be anything, so inside the function you can do almost nothing with it; a **constraint** (`T extends { id: number }`) says "anything with at least this shape" and unlocks those operations. All of it is erased at runtime: generics only exist for the compiler.

### Main subtopics, terms and exact wording

#### Generic syntax

| Pattern | Syntax | Use |
|---|---|---|
| Basic | `function first<T>(items: T[]): T` | Preserve the caller's type |
| Constraint | `<T extends { id: number }>` | Require certain properties |
| Multiple parameters | `<TBody, TResponse>` | Request and response types |
| Default | `<T = string>` | Fallback when not given or inferable |
| Generic interface/type | `interface Page<T> { items: T[] }` | Typed paginated responses |
| Generic class | `class ApiClient<T>` | Class tied to one type |
| `keyof` constraint | `<T, K extends keyof T>` | Property name that must exist on T |
| Constructor type | `new (page: Page) => T` | Create instances of a class generically |

#### Inference versus explicit type arguments

| Situation | What happens |
|---|---|
| `first(users)` | `T` inferred as `User` from the argument |
| `api.get<User>('/users/1')` | `T` must be written; nothing in the arguments says what comes back |
| `retry(() => api.get<User>(...))` | `T` flows from the function you pass in |

#### Playwright uses generics too

`base.extend<TestFixtures, WorkerFixtures>({...})` takes type arguments describing your fixtures [docs: playwright.dev test-fixtures, TypeScript section]. That is why fixture names and types autocomplete in `test('...', async ({ adminUser }) => ...)`.

### When to use it, when not, trade-offs

**Use:** when two or more helpers differ only by type (API client, factories, retry, paginated results), and when a function should return the same type it received.

**Do not:** when a plain type or a union is enough, or when the signature turns into something nobody can read (`<T, K extends keyof T, V extends T[K]>`).

**Trade-offs:**
- Less duplicated code and full autocomplete, at the cost of harder-to-read signatures.
- `get<T>` gives the caller a typed value, but the type is the caller's promise, not a check.
- Introduce a generic on the third repetition, not the first; premature abstraction costs the same here as anywhere.
- Unconstrained `T` is safer than `any` (the compiler still tracks it), but it limits what you can do with the value.

### Worked examples and exact surface to remember

In these examples `User`, `NewUser` and `Project` are plain interfaces like the ones in the Advanced Interfaces note (`User` has `id`, `email`, `role` and `name`; `NewUser` is `User` without `id`).

**1. Without and with a generic.**

```typescript
function firstAny(items: any[]): any { return items[0]; }
function first<T>(items: T[]): T { return items[0]; }

const a = firstAny(['x']);   // type: any
const b = first(['x']);      // type: string
```

**Does:** shows the generic keeping the element type [docs: typescriptlang handbook generics]. **You see:** hovering `a` shows `any`, hovering `b` shows `string`; `b.toFixed()` is a compile error, `a.toFixed()` is not.

**2. A typed API client.**

```typescript
import { APIRequestContext } from '@playwright/test';

export class ApiClient {
  constructor(private readonly request: APIRequestContext) {}

  async get<T>(url: string): Promise<T> {
    const response = await this.request.get(url);
    if (!response.ok()) {
      throw new Error(`GET ${url} failed: ${response.status()}`);
    }
    return (await response.json()) as T;
  }

  async post<TBody, TResponse>(url: string, data: TBody): Promise<TResponse> {
    const response = await this.request.post(url, { data });
    if (!response.ok()) {
      throw new Error(`POST ${url} failed: ${response.status()}`);
    }
    return (await response.json()) as TResponse;
  }
}
```

**Does:** one `get` and one `post` for every endpoint; the caller chooses the response type [docs: playwright.dev api-testing, class-apiresponse]. **You see:** `await api.get<User>('/api/users/1')` is typed `User`; `.emial` on it is `TS2551: Property 'emial' does not exist on type 'User'`. A non-2xx status throws with the URL and status in the message. Note the `await` before `.json()`: the old pattern `return response.json() as T` casts a Promise, not the data.

**3. Using the client.**

```typescript
const user = await api.get<User>('/api/users/1');
const created = await api.post<NewUser, User>('/api/users', { email: 'alex@example.com', role: 'user' });
```

**Does:** calls two endpoints with typed request and response. **You see:** a wrong field in the request object (for example `rol`) fails to compile; whether the server really returns a `User` is not checked.

**4. A constraint.**

```typescript
function getById<T extends { id: number }>(items: T[], id: number): T | undefined {
  return items.find(item => item.id === id);
}
```

**Does:** works for any array whose items have a numeric `id` [docs: typescriptlang handbook generics constraints]. **You see:** `getById(users, 1)` returns `User | undefined`; `getById(['a'], 1)` is a compile error because a string has no `id`.

**5. A generic factory.**

```typescript
function createFactory<T>(defaults: T) {
  return (overrides: Partial<T> = {}): T => ({ ...defaults, ...overrides });
}

const buildUser = createFactory<User>({
  id: 0, email: 'user@example.com', role: 'user', name: 'Alex',
});
const admin = buildUser({ role: 'admin' });
```

**Does:** one generator gives every entity a typed builder (builds on `Partial<T>` from the utility types note). **You see:** `admin` is typed `User`; `buildUser({ role: 'boss' })` is a compile error.

**6. A constructor type for page objects.**

```typescript
import { Page } from '@playwright/test';

abstract class BasePage { constructor(protected readonly page: Page) {} }
class LoginPage extends BasePage {}

function createPage<T extends BasePage>(PageClass: new (page: Page) => T, page: Page): T {
  return new PageClass(page);
}

const login = createPage(LoginPage, page);   // typed LoginPage
```

**Does:** `new (page: Page) => T` means "a class that takes a Page and produces a T". **You see:** `login` is typed `LoginPage` and has its methods; passing a class that does not extend `BasePage` is a compile error. (BasePage is defined here so the example is complete.)

**7. A generic retry helper.**

```typescript
async function retry<T>(fn: () => Promise<T>, attempts = 3): Promise<T> {
  let lastError: unknown;
  for (let i = 0; i < attempts; i++) {
    try { return await fn(); }
    catch (e) { lastError = e; }
  }
  throw lastError;
}

const user = await retry(() => api.get<User>('/api/users/1'));  // typed User
```

**Does:** retries a function that returns a Promise and gives back its result type unchanged. **You see:** `user` is typed `User` without writing a type at the call site. Use it for known-flaky setup calls only; it must not hide a real failure inside a test assertion.

**8. A typed fixture through `extend`.**

```typescript
import { test as base } from '@playwright/test';

type Fixtures = { api: ApiClient };

export const test = base.extend<Fixtures>({
  api: async ({ request }, use) => {
    await use(new ApiClient(request));
  },
});
```

**Does:** passes `Fixtures` as the type argument so `api` is available and typed in tests [docs: playwright.dev test-fixtures]. **You see:** `async ({ api }) => { const u = await api.get<User>('/api/users/1'); }` autocompletes.

### Broken -> fixed

**Trap: treating `as T` as validation.**

```typescript
async get<T>(url: string): Promise<T> {
  const response = await this.request.get(url);
  return response.json() as T;    // missing await, and the cast proves nothing
}
const user = await api.get<User>('/api/users/1');
console.log(user.role.toUpperCase());
```

**Does:** casts the JSON to `User` without checking it. **You see:** it compiles; if the API omits `role`, the run fails with `Cannot read properties of undefined (reading 'toUpperCase')`, away from the real cause.

**Fixed:** `(await response.json()) as T` for the typing, plus a status check and, for contracts that matter, a runtime check (explicit narrowing or a schema library; TODO(verify): which one the framework uses, if any) before the value is trusted.

**Second trap:** `function f(x: any): any` where a generic would keep the type. Write `function f<T>(x: T): T`.

### Commands to run

```bash
npx tsc --noEmit                         # type-check the generic code
npx tsc --noEmit --strict                # make sure strict-mode errors are not hidden
npx tsc --noEmit --noImplicitAny         # error if a missing type silently becomes any
npx playwright test --list               # confirm the typed fixtures still load
npx playwright test                      # run the tests
```

**Does:** the first three check the type-level behaviour; the last two prove the fixtures load and run [docs: typescriptlang tsc CLI; playwright.dev test-cli]. **You see:** no output and exit code 0 from `tsc` when clean, or `error TSxxxx` lines pointing at the bad call; hovering a generic call in the editor shows the inferred `T`.

### Manual angle

This is a pure language topic with no manual equivalent.

### Automation angle

Use generics for the API client, data factories, retry helpers and fixture typing. Keep the generic surface small: one `get<T>`, one `post<TBody, TResponse>`, one `createFactory<T>`. Best level: the framework helper layer, with runtime validation of API responses where a wrong shape would be costly.

### Checklist

- API client is generic, not one method per resource.
- `(await response.json()) as T` written correctly, with a status check.
- Factories are generic with `Partial<T>` overrides.
- Constraints used wherever a property is read.
- No `any` where a generic would work.
- Critical contracts validated at runtime, not only typed.
- Generics introduced on the third repetition.

### Quick revision points

- `T` is a type variable filled in at the call site or by inference.
- `extends` constrains what `T` can be.
- Generics are erased; `as T` is an assertion, not a check.
- `get<T>` needs `T` written because the compiler cannot see the server.
- Unconstrained `T` is still tracked by the compiler, unlike `any`.
- `base.extend<Fixtures>()` is a generic call.

### Try it (10 minutes)

1. Write `first(items: any[])` and `first<T>(items: T[])`, and compare the hover types.
2. Write `ApiClient.get<T>` against a public demo API using `request` in a Playwright test; call it with `User` and with a wrong type.
3. Add `getById<T extends { id: number }>` and call it with an array of strings.
4. Run `npx tsc --noEmit` after each step.

**You see:** hover types differ and `tsc` flags the bad calls. Tell Claude if one does not hold.

## Project example

**REAL (resume):** BASES_PLAYWRIGHT_AUTOMATION (Jan 2025 - present): a Playwright TypeScript UI E2E framework with API-assisted data setup/cleanup, reusable fixtures, meaningful assertions, review gates for AI-assisted drafts, and CI-ready execution on Azure DevOps.

**How I would set this up (standard practice):** a small generic `ApiClient` (`get<T>`, `post<TBody, TResponse>`) behind a fixture used by the API-assisted setup and cleanup, a generic `createFactory<T>` with `Partial<T>` overrides, and a runtime check on the responses that matter.

TODO(verify): the resume states API-assisted setup/cleanup and reusable fixtures, but not that the framework has a generic API client, a factory generator or schema validation. The old note's "in our framework" claims and the Java-versus-TypeScript generics comparison were removed or corrected (both erase generics; Java keeps runtime class information, TypeScript keeps no types at all).
TODO(practice-project): replace the standard-practice example with the real practice project.

## Answer (say this)

> Generics let me write one helper that works with many types without losing type information. The clearest example in a Playwright framework is a typed API client: one get of T, where the caller states the response type, so a field typo is a compile error instead of an undefined at runtime. Without generics I would write a method per endpoint or fall back to any. The same idea gives me factories with Partial overrides and typed fixtures. One limit I always state: casting the JSON to T is an assertion, not validation, so important contracts get a runtime check.

## Common interview Q&A

### Q: What are generics and why use them?

They let one function or class work with many types while keeping the type. The typed API client is the standard example: one `get<T>` instead of a method per resource or `any`.

### Q: What does `T extends { id: number }` mean?

A constraint: `T` can be any type that has at least a numeric `id`. Inside the function `item.id` is safe, and a type without `id` fails to compile.

### Q: Does `response.json() as T` guarantee the response matches `T`?

No. `as` is an assertion and types are erased at runtime. The correct form also awaits the call: `(await response.json()) as T`. For contracts that matter I validate at runtime.

### Q: Do you need to write the type argument every time?

Not when it can be inferred from arguments, like `first(users)`. For `api.get<User>()` I write it, because the compiler cannot see what the server will send.

### Q: When would you not use generics?

When a plain type or union is enough, or when the signature becomes hard to read. I add one on the third repetition, not the first.

### Q: How is this different from using `any`?

`any` switches checking off for that value. A generic keeps the type through the function, so the compiler still checks what I do with the result.

### Q: How do TypeScript generics compare with Java's?

Syntax is similar. Both erase type arguments, but Java keeps class information at runtime and TypeScript keeps no types at all, so a TypeScript cast on JSON cannot be checked at runtime.

### Q: Where does Playwright itself use generics?

`base.extend<Fixtures>()` takes the fixture types as type arguments, which is why fixtures are typed in tests.

## Weak areas to watch

- Using `any` where a generic would keep the type.
- Leaving `T` unconstrained when the body needs properties.
- Saying `as T` validates the response.
- Writing `return response.json() as T` without `await`.
- Skipping the status check, so an error body is cast to `T`.
- Over-generalising signatures with several type parameters.
- Claiming a generic API client or factory exists in the real project without checking.

## Key takeaway

> **A generic keeps the type through reusable code, but `as T` on a response is only an assertion: types are erased, so validate what matters.**
