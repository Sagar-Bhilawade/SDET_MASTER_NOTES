# Advanced Interfaces and Utility Types

## What it is

Utility types are TypeScript's built-in tools for **deriving** one type from another: `Partial`, `Required`, `Pick`, `Omit`, `Record`, `Readonly`. Together with interface extension, intersections, `typeof` and `as const`, they let you describe related shapes from a single source instead of writing near-copies.

They solve type drift: hand-copied interfaces that quietly stop matching the original. In a Playwright framework they sit in the test-data and API-contract layer: factories, request and response shapes, role-keyed data, config and page object hierarchies.

## Why it matters

Basic types show you can write TypeScript; utility types show you can design with it. Interviewers check whether you derive types the way a good engineer avoids duplicating code.

- **Weak answer:** "I write an interface for each shape I need."
- **Strong SDET answer adds:** `Partial<User>` for factory overrides, `Omit`/`Pick` for request and response shapes, `Record<Role, User>` so a missing case fails to compile, `Readonly` for shared data (and that it is shallow), `typeof` plus `as const` for config, and "derive, do not duplicate" as the reason.

## Topic breakdown

### How it works, in plain words

A utility type is a function that runs on types at compile time: give it a type, and it returns a new type. `Partial<User>` returns "User, but every field optional". `Omit<User, 'password'>` returns "User without `password`". Because the new type is computed from `User`, when `User` changes the derived types follow automatically; hand-written copies would not. Intersections (`A & B`) and `extends` combine types, and `typeof value` lifts a type out of a real object so you do not describe it twice. All of this exists only at compile time; none of it exists when the tests run.

### Main subtopics, terms and exact wording

#### Utility types

| Utility | Result | Use in automation |
|---|---|---|
| `Partial<T>` | Every property optional | Factory overrides |
| `Required<T>` | Every property mandatory | Fully resolved config |
| `Readonly<T>` | Every property `readonly` (shallow) | Shared data tests must not reassign |
| `Pick<T, K>` | Only the listed properties | Credentials from a user |
| `Omit<T, K>` | Everything except the listed properties | Create-request and response shapes |
| `Record<K, V>` | Object with keys `K` and values `V` | Test data per role |
| `ReturnType<typeof fn>` | The return type of a function | Reuse a helper's result type |
| `Awaited<T>` | The type inside a Promise | Type of an awaited value |

All are listed in the handbook utility-types page [docs: typescriptlang utility types].

#### Combining and deriving

| Tool | What it does | Example |
|---|---|---|
| `interface B extends A` | B has everything in A plus more | Page object hierarchy |
| Intersection `A & B` | A value that is both A and B | Combined context for a test |
| `keyof T` | Union of T's property names | `'id' \| 'email' \| ...` |
| `typeof value` | The type of an existing value | `type Config = typeof config` |
| `as const` | Literal, readonly type for an object or array | Config and constant maps |
| `satisfies` | Checks a value against a type without widening it | Config validated but still literal |
| Indexed access `T['k']` | The type of one property | `User['role']` |

#### `readonly` is shallow

`Readonly<T>` and the `readonly` modifier stop reassigning a property, but not changing something inside it: `Readonly<{ tags: string[] }>` still lets you `push` into `tags`. For deep protection use `as const` or a deep-readonly helper (TODO(verify): which approach, if any, the project uses).

### When to use it, when not, trade-offs

**Use:** derive request, response, override and keyed shapes from one source interface; use `Record<Union, T>` where every case must be covered.

**Do not:** build deeply nested type gymnastics that nobody can read, or derive a type when the shape really is different (a response with different fields deserves its own interface).

**Trade-offs:**
- Derived types remove drift, but a long chain of `Omit<Pick<...>>` is harder to read than one small interface.
- `Partial` allows `{}` and also explicit `undefined`, so required fields can be missing; the factory's defaults are what make the result complete.
- `Readonly` is a compile-time check only and shallow.
- Everything here disappears at runtime, so none of it validates real API data.

### Worked examples and exact surface to remember

**1. The base interface used below.**

```typescript
type Role = 'admin' | 'user' | 'viewer';

interface User {
  id: number;
  email: string;
  password: string;
  role: Role;
  name: string;
  createdAt: string;
}
```

**Does:** defines the single source `User`, now including `password` and `createdAt` so the derived types below make sense. **You see:** nothing at runtime; this is the type all the others derive from.

**2. `Partial<T>` for a factory.**

```typescript
import { randomUUID } from 'crypto';

function buildUser(overrides: Partial<User> = {}): User {
  return {
    id: Date.now(),
    email: `user-${randomUUID()}@example.com`,
    password: 'Pa55word!',
    role: 'user',
    name: 'Alex',
    createdAt: new Date().toISOString(),
    ...overrides,
  };
}

const admin = buildUser({ role: 'admin' });
```

**Does:** returns a complete `User` with defaults, replacing only the fields passed in [docs: typescriptlang utility types Partial]. **You see:** `admin.role` is `'admin'`; `buildUser({ role: 'boss' })` is a compile error because `'boss'` is not a `Role`. The unique email per call also helps parallel tests avoid collisions.

**3. `Pick` and `Omit` for API shapes.**

```typescript
type LoginCredentials = Pick<User, 'email' | 'password'>;
type UserResponse     = Omit<User, 'password'>;          // the API never returns it
type NewUser          = Omit<User, 'id' | 'createdAt'>;  // the server generates these
```

**Does:** derives three shapes from `User` [docs: typescriptlang utility types Pick, Omit]. **You see:** passing an object with a `password` property to a function typed `UserResponse` as an object literal is an excess-property error. Whether a field is really absent from a real response is a runtime fact these types cannot check.

**4. `Record` forces every case.**

```typescript
const testUsers: Record<Role, User> = {
  admin:  buildUser({ role: 'admin' }),
  user:   buildUser({ role: 'user' }),
  viewer: buildUser({ role: 'viewer' }),
};
```

**Does:** maps each role to a user. **You see:** if `'auditor'` is added to `Role`, this object fails with an error like `Property 'auditor' is missing in type ... but required in type 'Record<Role, User>'` until the entry is added (TODO(verify): exact wording by TS version).

**5. `Readonly` and its limit.**

```typescript
const reference: Readonly<{ plan: string; tags: string[] }> = { plan: 'pro', tags: ['a'] };

reference.plan = 'free';   // error
reference.tags.push('b');  // allowed: readonly is shallow
```

**Does:** shows that the property cannot be reassigned but its inner array can be changed [docs: typescriptlang utility types Readonly]. **You see:** error `Cannot assign to 'plan' because it is a read-only property` on line one, and no error on the second line.

**6. Interface extension for page objects.**

```typescript
import { Page } from '@playwright/test';

interface HasUrl {
  readonly url: string;
  navigate(): Promise<void>;
}
interface AuthenticatedPage extends HasUrl {
  logout(): Promise<void>;
}

class DashboardPage implements AuthenticatedPage {
  readonly url = '/dashboard';
  constructor(private readonly page: Page) {}
  async navigate() { await this.page.goto(this.url); }
  async logout()   { await this.page.getByRole('button', { name: 'Log out' }).click(); }
}
```

**Does:** a function that accepts `AuthenticatedPage` works with any class that implements it [docs: typescriptlang handbook classes]. **You see:** removing `logout` from the class gives `Class 'DashboardPage' incorrectly implements interface 'AuthenticatedPage'`.

**7. Intersection for a composed test context.**

```typescript
type AuthContext = { token: string };
type DbContext = { dbName: string };
type TestContext = AuthContext & DbContext;

const ctx: TestContext = { token: 't', dbName: 'qa' };
```

**Does:** builds a type that has the properties of both. **You see:** omitting either property is an error.

**8. `typeof` plus `as const` for config.**

```typescript
const config = {
  baseURL: 'http://localhost:3000',
  timeout: 30_000,
  browsers: ['chromium', 'firefox'],
} as const;

type Config = typeof config;
type BrowserName = (typeof config.browsers)[number];  // 'chromium' | 'firefox'
```

**Does:** derives `Config` from the object and a union of browser names from the array [docs: typescriptlang handbook typeof, const assertions]. **You see:** `BrowserName` is the union `'chromium' | 'firefox'`; assigning `config.timeout = 1` is an error because everything is `readonly`.

### Broken -> fixed

**Trap: copy-pasted interfaces that drift.**

```typescript
interface User { id: number; email: string; role: Role; }
interface UserOverrides { id?: number; email?: string; role?: string; }  // copy, already wrong
```

**Does:** the override copy types `role` as `string`. **You see:** `buildUser({ role: 'admni' })` compiles, and the typo becomes a runtime 403. When `User` gains a field, the copy is silently out of date.

**Fixed:** `type UserOverrides = Partial<User>`. One source, no drift.

**Second trap:** `Readonly<T>` on shared data and then mutating a nested array. It compiles, and the shared data changes for later tests in the same worker. Use `as const` or copy the data per test.

### Commands to run

```bash
npx tsc --noEmit                          # catches the type errors shown above
npx tsc --noEmit --strict                 # force strict even if tsconfig is loose
npx tsc --noEmit --noUncheckedIndexedAccess   # arr[0] becomes T | undefined
npx tsc --noEmit --declaration --emitDeclarationOnly --outDir ./types-out   # inspect what types the project exports
npx playwright test                       # runs tests; does not report type errors
```

**Does:** type-check with different strictness, or emit only `.d.ts` files to inspect derived types [docs: typescriptlang tsc CLI]. **You see:** `error TS...` lines for any mismatch, or no output and exit code 0 when clean. Hover in the editor to see what a derived type resolves to.

### Manual angle

This is a pure language topic with no manual equivalent.

### Automation angle

Use `Partial` for test-data builders, `Omit` and `Pick` for API request and response types, `Record<Role, ...>` for role-based data and `typeof config` for settings. These keep fixtures and page objects consistent as the data model changes. Best level: the data and API-contract layer of the framework; do not use types as a substitute for assertions on the real response.

### Checklist

- Factories take `Partial<T>` overrides.
- Request and response shapes derived with `Pick`/`Omit`.
- Role-keyed data typed `Record<Role, T>`.
- Shared reference data marked `Readonly`, remembering it is shallow.
- Config derived with `as const` and `typeof`.
- Page object hierarchy built with `extends` or `implements`.
- No hand-duplicated interfaces.

### Quick revision points

- Derive, do not duplicate.
- `Partial` = all optional; `Required` = all mandatory.
- `Pick` keeps; `Omit` removes.
- `Record<Union, T>` forces every case.
- `Readonly` is shallow.
- `as const` keeps literal types; `typeof` lifts a type from a value.
- All of it is erased at runtime.

### Try it (10 minutes)

1. Create `User` and `buildUser(overrides: Partial<User>)`; call it with `{ role: 'admin' }` and then with a bad role.
2. Define `NewUser = Omit<User, 'id' | 'createdAt'>` and pass an object that includes `id`.
3. Build `Record<Role, User>`, then add a new role to the union and watch the error.
4. Run `npx tsc --noEmit` after each change.

**You see:** an error at each wrong step in the editor and in `tsc`. Tell Claude if one does not hold.

## Project example

**REAL (resume):** BASES_PLAYWRIGHT_AUTOMATION (Jan 2025 - present): a Playwright TypeScript UI E2E framework with API-assisted data setup/cleanup, reusable fixtures, meaningful assertions, review gates for AI-assisted drafts, and CI-ready execution on Azure DevOps.

**How I would set this up (standard practice):** one `User` interface as the source, a `buildUser(overrides: Partial<User>)` factory used by the API-assisted setup, `Omit`/`Pick` request and response types, and a `Record<Role, User>` map so adding a role forces the data to be updated.

TODO(verify): the resume does not state which utility types, factories or data shapes the framework uses. The old note's "the pattern I lean on most" and "Java does not have an equivalent" claims were removed.
TODO(practice-project): replace the standard-practice example with the real practice project.

## Answer (say this)

> Utility types let me derive types from one source instead of copying them. In a Playwright framework I use Partial for factory overrides, Pick and Omit for request and response shapes, and Record over a union of roles so a missing case fails to compile. For example, buildUser takes Partial of User and merges over defaults, so a test states only the field it is testing. The principle is derive, do not duplicate, because copied interfaces drift. Two limits worth stating plainly: Readonly is shallow, and all of this is erased at runtime, so it never validates real API data at all.

## Common interview Q&A

### Q: How do you type a factory function?

`Partial<T>` for the overrides parameter and the full `T` as the return type, merging over defaults. The test names only the field under test.

### Q: What is the difference between `Pick` and `Omit`?

`Pick` keeps the listed fields; `Omit` removes them. I choose whichever names fewer fields.

### Q: Why derive types instead of writing them out?

Copies drift. When the original changes, a copy keeps the old shape and misleads the next reader. Deriving keeps one source.

### Q: What does `as const` do?

It makes values literal and readonly instead of widening them to `string` or `number`. With `typeof` it lets me derive a type from a config object.

### Q: When would you use `Readonly`?

For shared reference data tests should not reassign. It is shallow, so nested objects and arrays can still be changed.

### Q: Why `Record<Role, User>` rather than a plain object?

Adding a role to the union makes the object fail to compile until it is handled, so a case cannot be forgotten.

### Q: `interface` extends versus intersection?

`extends` works on interfaces and reports conflicting property types as an error. An intersection `A & B` combines any types, but conflicting properties silently become `never`.

### Q: Do these types check the real API response?

No. They are erased at runtime. Real responses need explicit checks or schema validation.

## Weak areas to watch

- Duplicating interfaces instead of deriving.
- Typing factory parameters as the full type, so tests must pass every field.
- Plain objects for role-keyed data, which hides missing cases.
- Believing `Readonly` is deep.
- Forgetting `as const`, so literals widen to `string`.
- Claiming derived types prove the API contract.

## Key takeaway

> **Derive, do not duplicate: `Partial`, `Pick`, `Omit` and `Record` keep one source of truth, but they are compile-time only and do not validate real data.**
