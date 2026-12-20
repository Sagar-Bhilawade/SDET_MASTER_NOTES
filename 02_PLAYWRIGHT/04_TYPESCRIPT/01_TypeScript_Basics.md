# TypeScript Basics for Test Automation

## What it is

TypeScript is JavaScript plus a type system that is checked **before** the code runs. You describe the shape of your data and functions (strings, numbers, objects, unions), and the compiler or editor tells you when code does not match.

It solves one test-automation problem: mistakes in test code (a misspelled field, a value that can be `null`, a wrong argument) that would otherwise appear as a runtime failure minute eight of a CI run. It sits in the authoring and CI-check layer of the framework: fixtures, page objects, test data and API response shapes.

## Why it matters

Interviewers use TypeScript questions to tell someone who copies test scripts from someone who designs framework code that other people use.

- **Weak answer:** "TypeScript is JavaScript with types, so it has fewer bugs."
- **Strong SDET answer adds:** where types help in a framework (fixtures, page objects, test data, API shapes), `type` versus `interface`, `any` versus `unknown`, null handling with `strict`, the fact that types are erased at runtime (an annotation does not validate an API response), and the fact that `npx playwright test` does not type-check, so a separate `tsc --noEmit` step is needed.

## Topic breakdown

### How it works, in plain words

You write TypeScript in `.ts` files. A type checker (the TypeScript compiler `tsc`, or your editor) reads the code, works out the type of every value (often by **inference**, so you do not write it), and reports an error when a type does not fit. After that check, the types are **removed**: what actually runs is plain JavaScript. So types are a development-time safety net, not a runtime guarantee.

Playwright Test is a special case. It reads your `.ts` files and strips the types to run them, but it does **not** report type errors itself [docs: playwright.dev test-typescript]. Type errors only show up in your editor or when you run `npx tsc --noEmit`. If you want a typo to fail the build, you must run that check, usually as a CI step before the tests.

### Main subtopics, terms and exact wording

#### Basic annotations and inference

| Term | Meaning | Example |
|---|---|---|
| Primitive types | `string`, `number`, `boolean` | `const retries: number = 3;` |
| Array | `T[]` or `Array<T>` | `const tags: string[] = ['smoke'];` |
| Inference | The compiler works the type out from the value | `const retries = 3;` is `number` |
| Literal type | A single exact value as a type | `'admin'` |
| Union | One of several types | `'admin' \| 'user'` |
| Optional property | May be absent | `name?: string` |
| `readonly` | Cannot be reassigned after creation | `readonly createdAt: string` |
| Return type | Written after the parameter list | `function f(): User` |
| Default parameter | Value used when the argument is missing | `role = 'user'` |

Rule of thumb: annotate function parameters, return types of shared helpers, and shared object shapes. Let inference handle local variables.

#### `type` versus `interface`

| | `interface` | `type` alias |
|---|---|---|
| Object shapes | Yes | Yes |
| Extend | `interface B extends A` | Intersection: `type B = A & {...}` |
| Declaration merging | Yes (two same-name interfaces merge) | No |
| Unions (`'pass' \| 'fail'`) | No | Yes |
| Aliases for primitives, tuples, mapped types | No | Yes |

Practical rule: `interface` for object shapes, `type` for unions, intersections and aliases. Consistency in the codebase matters more than which one you pick.

#### `any`, `unknown`, `never`

| Type | Meaning | Use |
|---|---|---|
| `any` | Turns off checking for that value, and the looseness spreads to values derived from it | Avoid; last-resort escape hatch |
| `unknown` | Could be anything, but you must narrow it before use | Data from outside: `response.json()`, parsed files, env |
| `never` | A value that can never occur | Exhaustive checks, functions that always throw |

#### Narrowing and null safety

| Tool | Example |
|---|---|
| `typeof` check | `typeof body === 'string'` |
| `in` check | `'email' in body` |
| Null check | `if (text !== null) { ... }` |
| Optional chaining | `user?.name` |
| Nullish coalescing | `name ?? 'Guest'` |
| Non-null assertion | `text!` (you tell the compiler it is not null; no runtime check) |

`strictNullChecks` (part of `strict`) is what makes `string | null` a real type that you must handle [docs: typescriptlang tsconfig strict].

#### Compile-time only (type erasure)

A type annotation such as `const u: User = await res.json()` tells the compiler what you expect. It does not check what arrived. If the API returns a different shape, the type is wrong and the failure appears later at runtime. For contracts that matter, validate with a schema library (TODO(verify): which schema library, if any, the framework uses; the resume does not state one).

### When to use it, when not, trade-offs

**Use:** types on shared contracts (fixtures, page objects, test data, API shapes), `strict` mode on from the start, `unknown` for external data, and `tsc --noEmit` in CI.

**Do not:** annotate every local variable (inference does it), reach for `any` to silence an error, or use `!` to avoid thinking about null.

**Trade-offs:**
- Strict types cost a little speed when writing, and save debugging time when the suite grows.
- Turning on `strict` in an existing loose codebase produces many errors at once; it can be adopted per flag.
- A type error does not stop a Playwright run on its own; only a separate `tsc` step does.
- Types describe what you expect; they do not prove it at runtime.

### Worked examples and exact surface to remember

**1. Annotations, inference and an interface.**

```typescript
interface User {
  id: number;
  email: string;
  role: 'admin' | 'user' | 'viewer';
  name?: string;               // optional
  readonly createdAt: string;  // cannot be reassigned
}

const retries = 3;                      // inferred: number
const tags: string[] = ['smoke', 'regression'];
```

**Does:** defines the shape of a test user, with a union of literals for the role, an optional name and a read-only field [docs: typescriptlang handbook everyday types]. **You see:** nothing at runtime; in the editor `retries` shows as `number`.

**2. A typed helper with a default and a return type.**

```typescript
function buildUser(email: string, role: User['role'] = 'user'): User {
  return { id: Date.now(), email, role, createdAt: new Date().toISOString() };
}

const a = buildUser('alex@example.com', 'admni');
```

**Does:** builds a valid `User`; the last line passes a misspelled role. **You see:** the compiler reports an error such as `TS2345: Argument of type '"admni"' is not assignable to parameter of type '"admin" | "user" | "viewer"'` (TODO(verify): exact wording differs by TypeScript version). The same typo in a plain `string` field would only show up as a 403 at runtime.

**3. `type` versus `interface` in use.**

```typescript
interface BasePageInfo { url: string; }
interface AdminPageInfo extends BasePageInfo { permissions: string[]; }

type Status = 'pass' | 'fail' | 'skip';             // a union: only `type` can do this
type Result = { name: string } & { duration: number }; // intersection
```

**Does:** extends an interface, and uses `type` for a union and an intersection. **You see:** no output; `let s: Status = 'maybe'` would be a compile error.

**4. `unknown` instead of `any` for an API body.**

```typescript
import { test, expect } from '@playwright/test';

test('the API returns a user with an email', async ({ request }) => {
  const response = await request.get('/api/users/1');
  const body: unknown = await response.json();

  if (typeof body !== 'object' || body === null || !('email' in body)) {
    throw new Error('Unexpected response shape');
  }
  expect(typeof body.email).toBe('string');
});
```

**Does:** reads the JSON as `unknown` and narrows it before using `body.email` [docs: typescriptlang handbook narrowing]. **You see:** the test passes when the body is an object with an `email`, and fails with `Unexpected response shape` otherwise. Using `body.email` before the check is a compile error (`'body' is of type 'unknown'`).

**5. Null handling on `textContent()`.**

```typescript
const text = await page.getByTestId('total').textContent(); // string | null

// Better: let Playwright assert and wait for you
await expect(page.getByTestId('total')).toHaveText('$99');

// If you need the string itself:
expect(text).not.toBeNull();
expect(text!.trim()).toBe('$99');
```

**Does:** shows that `textContent()` returns `string | null` and two ways to deal with it [docs: playwright.dev class-locator]. **You see:** with `strict` on, `text.trim()` without the check is `error TS18047: 'text' is possibly 'null'` (TODO(verify): code number by TS version). `expect(text).not.toBeNull()` does not narrow the type for the compiler, so `!` is still needed; the `toHaveText` line is the cleaner choice because it also auto-retries.

**6. Typed page object method and a typo caught.**

```typescript
import { Page } from '@playwright/test';

interface Credentials { email: string; password: string; }

export async function login(page: Page, credentials: Credentials): Promise<void> {
  await page.getByLabel('Email').fill(credentials.emial);
}
```

**Does:** `credentials.emial` is a typo for `email`. **You see:** `TS2551: Property 'emial' does not exist on type 'Credentials'. Did you mean 'email'?` in the editor or from `npx tsc --noEmit`. In untyped JavaScript the same typo would pass `undefined` to `fill` at runtime.

**7. A typed fixture.**

```typescript
import { test as base } from '@playwright/test';

type Fixtures = { adminUser: User };

export const test = base.extend<Fixtures>({
  adminUser: async ({}, use) => {
    await use(buildUser('admin@example.com', 'admin'));
  },
});
```

**Does:** declares a fixture with a type, so tests that ask for `adminUser` get autocomplete [docs: playwright.dev test-fixtures]. **You see:** in a test, `({ adminUser })` is typed as `User`; asking for an undeclared fixture name is a compile error.

### Broken -> fixed

**Trap: assuming the type is the truth.**

```typescript
const user: User = await (await request.get('/api/users/1')).json();
console.log(user.role.toUpperCase());
```

**Does:** annotates the response as `User` without checking it. **You see:** it compiles; if the API drops `role`, the run fails with `Cannot read properties of undefined (reading 'toUpperCase')`. The type was only a promise.

**Fixed:**

```typescript
const body: unknown = await (await request.get('/api/users/1')).json();
// narrow it, or validate with a schema, before treating it as User
```

**Second trap: expecting Playwright to fail on type errors.** A test file with a type error still runs under `npx playwright test`. Add `npx tsc --noEmit` as its own step (in CI and locally) [docs: playwright.dev test-typescript].

### Commands to run

```bash
npx tsc --version                       # which TypeScript the project uses
npx tsc --noEmit                        # type-check the whole project, write no files
npx tsc --noEmit -p tsconfig.json       # type-check with a named config
npx tsc --noEmit --watch                # keep checking while you edit
npx tsc --init                          # create a starter tsconfig.json
npx playwright test                     # run tests (does NOT report type errors)
npx playwright test --list              # list tests without running them
```

**Does:** `tsc --noEmit` checks types only, so it is safe in CI; `npx playwright test` runs the tests. **You see:** `tsc` prints nothing and exits 0 when clean, or lists `file(line,col): error TSxxxx: message` lines and exits non-zero [docs: typescriptlang tsc CLI].

Common `tsconfig.json` flags to know:

| Flag | Effect |
|---|---|
| `strict` | Turns on the strict family (`strictNullChecks`, `noImplicitAny`, `strictFunctionTypes`, ...) |
| `noImplicitAny` | Error when a type would silently become `any` |
| `strictNullChecks` | `null` and `undefined` are separate types |
| `noUncheckedIndexedAccess` | `arr[0]` becomes `T \| undefined` |
| `target`, `module` | Output language level and module system |
| `esModuleInterop` | Smoother default imports from CommonJS packages |
| `resolveJsonModule` | Allows `import data from './data.json'` with types |

### Manual angle

This is a pure language topic with no manual equivalent.

### Automation angle

Use types where other code depends on them: fixtures, page object methods, test-data builders and API response shapes. Keep `strict` on, run `npx tsc --noEmit` before the test step in CI, and treat external data as `unknown`. Best level: framework code and the CI gate. Types never replace assertions; they only catch a class of mistakes earlier.

### Checklist

- `strict: true` in `tsconfig.json`.
- Union literals for constrained values (roles, statuses).
- Return types on shared helpers.
- `unknown` plus narrowing for external data, never `any`.
- Null handled explicitly; `!` only after a real check.
- `interface` for objects, `type` for unions and aliases.
- `npx tsc --noEmit` runs separately from the tests.
- Types are compile-time only; critical contracts get runtime validation.

### Quick revision points

- Types are erased; they check code, not data.
- `npx playwright test` does not type-check; `tsc --noEmit` does.
- `unknown` forces narrowing; `any` switches checking off.
- `textContent()` returns `string | null`.
- Union of literals turns a data typo into a compile error.
- Annotate contracts; let inference do the rest.

### Try it (10 minutes)

1. In a scratch Playwright project, create `User` with `role: 'admin' | 'user'` and write `buildUser`.
2. Call it with `'admni'` and note the editor error; then run `npx tsc --noEmit` and note the same error.
3. Run `npx playwright test` on a file containing that typo and see whether the run reports the type error.
4. Change `const body: unknown = await response.json()` and try `body.email` before and after narrowing.

**You see:** the editor and `tsc` flag the typo; per the docs, the Playwright run itself does not type-check. Tell Claude if any step does not hold.

## Project example

**REAL (resume):** BASES_PLAYWRIGHT_AUTOMATION (Jan 2025 - present): a Playwright TypeScript UI E2E framework with API-assisted data setup/cleanup, reusable fixtures, meaningful assertions, review gates for AI-assisted drafts, and CI-ready execution on Azure DevOps.

**How I would set this up (standard practice):** `strict` on, typed fixtures and page objects, a union of literals for roles and statuses, API responses read as `unknown` and validated before use, and `npx tsc --noEmit` as its own CI step before `npx playwright test`.

TODO(verify): the resume states TypeScript as the language of the framework but nothing about `strict`, lint rules, schema validation or a `tsc` CI step. The old note's "in our framework" claims and the "typo caught at minute eight" framing were removed.
TODO(practice-project): replace the standard-practice example with the real practice project.

## Answer (say this)

> TypeScript adds compile-time types to JavaScript, so mistakes in test code show up in the editor or a type-check step instead of in the middle of a CI run. In a Playwright framework the value is in typed fixtures, page objects and API response shapes. For example, a role typed as a union of literals turns a misspelled role into a compile error, not a confusing 403. Two limits I always state: Playwright runs tests without type checking, so I run tsc with noEmit as a separate step, and types are erased at runtime, so an annotated API response is not validated. I use unknown plus narrowing for external data.

## Common interview Q&A

### Q: Why TypeScript over JavaScript for test automation?

Mistakes are caught before the run: typos, wrong argument types, unhandled null. It also documents framework code, because typed fixtures and page objects show other people what is available.

### Q: What is the difference between `type` and `interface`?

Both describe object shapes. Interfaces can be extended and merged; types can also express unions, intersections and aliases. I use interface for objects and type for the rest, and keep it consistent.

### Q: What is the difference between `any` and `unknown`?

`any` switches checking off and the looseness spreads. `unknown` accepts anything but forces me to narrow before use. For `response.json()` I use `unknown`.

### Q: Does TypeScript guarantee an API response matches your type?

No. Types are erased at compile time, so an annotation is an expectation, not a check. For important contracts I validate at runtime, for example with a schema library or explicit narrowing.

### Q: Does `npx playwright test` fail on a type error?

Per the Playwright docs it does not type-check; it only strips types to run the code. I run `npx tsc --noEmit` as a separate step so type errors fail the pipeline.

### Q: What does `strict` give you?

It turns on a group of checks, notably `strictNullChecks` and `noImplicitAny`, so `null` must be handled and nothing silently becomes `any`.

### Q: When is `!` acceptable?

Only right after a real check, or where the framework guarantees the value. Otherwise it is a way to hide a possible null.

### Q: How much TypeScript does an SDET need?

Enough to design typed fixtures, page objects, data builders and API shapes, and to explain my own framework code. Not advanced type-level programming.

## Weak areas to watch

- Using `string` where a union of literals would catch typos.
- Reaching for `any` to silence an error.
- Claiming types validate runtime data.
- Believing a type error fails `npx playwright test`.
- Using `!` to avoid handling null.
- Over-annotating local variables.
- Presenting "typo caught at minute eight" style stories as real project results.

## Key takeaway

> **Types catch mistakes before the run, but they are erased at runtime and Playwright does not enforce them: run `tsc --noEmit` in CI and validate external data.**
