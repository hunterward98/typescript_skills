---
name: ts-runtime-boundary
description: >-
  Consult when data crosses the boundary between TypeScript's compile-time types and the actual runtime:
  network responses, JSON, user input, the filesystem, `localStorage`, `process.env`, third-party data.
  Covers the core truth that a type annotation is a CLAIM, not a runtime guarantee; validating external
  data with a schema library that DERIVES the type so check and type can't drift; generating types from
  schemas (OpenAPI/GraphQL) rather than from sample data; the fact that you can't test a type at runtime;
  and preferring ECMAScript features over TS-only ones. Read this before trusting a `fetch().json()`
  result, before hand-writing a type for an external API, or when a value typed as X is actually Y at runtime.
---

# The TypeScript runtime boundary

Types are fully erased (ts-type-system-model), so **a type annotation is a claim about runtime, not a guarantee.** Everywhere untyped data enters your program, that claim can be false — and TS won't catch it, because there's nothing left at runtime to check. This skill is about making the boundary safe.

## The boundary rules at a glance
| At the boundary | Do |
|-----------------|-----|
| External data enters (network, JSON, input, FS, env) | **Validate** it against a schema that *derives* the TS type |
| You need a type for an external API/format | **Generate** it from the source of truth, don't hand-write from samples |
| You want a "runtime type check" | You can't — encode the distinction in **values** (a discriminant, a brand, a validator) |
| Choosing a language feature | Prefer **ECMAScript** features over TS-only ones |

## A type is a claim, not a guarantee
`const user: User = await res.json()` tells the checker to *trust* you. At runtime `res.json()` is `any`-shaped data from the network; if the server sends something else, every later `user.name` is a lie the checker already "approved." Runtime types routinely differ from declared types — a `boolean`-typed value can be `"ON"` at runtime because a JS caller (or bad network data) passed it. **Don't trust the annotation at the boundary; verify the data.**

## Validate external data — with a schema that derives the type
The failure mode of hand-written validation is **drift**: a `isUser()` guard and the `User` type are maintained separately and slowly disagree. The fix is a schema library (zod, valibot, io-ts, etc.) where you write the schema ONCE and the type is *derived from it*, so the check and the type can't diverge:

```ts
import { z } from 'zod';

const User = z.object({ id: z.string(), name: z.string(), age: z.number() });
type User = z.infer<typeof User>;            // type derived from the schema

async function loadUser(res: Response): Promise<User> {
  return User.parse(await res.json());        // throws on bad data; return value is User
}
```

Now `User` (the type) and `User` (the runtime check) are the same source of truth. This is the runtime counterpart to "make illegal states unrepresentable" (ts-type-design): catch bad data at the door, then the typed interior is honest. Validating a broad type into a specific one (e.g. `Map<string,string>` → a precise record) is the same pattern and flags errors at load time.

`.parse()` THROWS on bad data (fine for a boundary where bad input is exceptional). When malformed input is *expected* and you'd rather not throw, use `.safeParse()`, which returns a discriminated result you handle like any typed error (ts-async-and-errors) instead of a `try/catch`:

```ts
const result = User.safeParse(await res.json());
if (!result.success) return { type: 'invalid', issues: result.error.issues };
const user = result.data;                     // typed User
```

A few modern conventions worth keeping: derive every external type with `z.infer` rather than declaring it twice; co-locate one schema per boundary (the API client, the env loader, the form) as the single source of truth; brand IDs in the schema (`z.string().brand<'UserId'>()`) so ts-classes-and-interfaces's nominal typing survives validation; and validate `process.env` through a schema at startup so a missing/!-typed variable fails loudly rather than surfacing as `undefined` deep in the app. (zod is the de-facto default; valibot/arktype follow the same derive-the-type principle if you need a smaller bundle or different ergonomics.)

## Generate types from schemas, not from samples
Don't hand-write a type from the example data you happened to see — you'll miss edge cases and get nullability wrong (the *Effective TypeScript* GeoJSON type that omitted `GeometryCollection` caused a real bug). Instead, **generate** types from the authoritative schema:
- GraphQL → schema-codegen tooling (Apollo/Relay).
- REST → OpenAPI / JSON-Schema via `json-schema-to-typescript`.
- RPC → gRPC/Thrift from the `.proto`/IDL.
- Last resort, no schema → `quicktype` from data (still incomplete unless the dataset is finite).

This keeps client and server (and other clients) from drifting, because they share one source of truth. Keep generated types checked in / regenerated in CI. (The same idea drives ORMs like TypeORM: generate typesafe DB access from the schema rather than hand-typing raw query results, which come back `any`.)

## You can't test a type at runtime — encode it in values
Because types are erased, there is no runtime test for "is this a `Rectangle`?" when `Rectangle` is an interface. Recover the distinction with a **value**: a literal discriminant (a `kind`/`type` tag — ts-narrowing-and-guards), a class (whose constructor is a real value, so `instanceof` works), or a brand/validator. If you need the information at runtime, it must live in a value, not only in a type.

## Prefer ECMAScript features over TS-only ones
TS-only constructs that emit special runtime code (or no standard code) are a liability at the boundary and over time. Prefer standard ECMAScript:
- **`enum`** → a union of string literals (still genuinely discouraged — unsafe, ts-type-design).
- **`namespace`** → ES modules (ts-migration-and-interop).
(Two TS-only features that the books also flag — decorators and parameter properties — are NOT on this avoid list: standard decorators are ECMAScript-track and shipped since TS 5.0, and we prefer typed parameter properties. See ts-classes-and-interfaces. The one decorator caveat that remains is that a *member-adding* decorator isn't reflected in the type.)
- Use modern ES generally: `let`/`const`, `for-of`, `async`/`await`, arrow functions, `??` (not `||`: `0 ?? 10` is `0` but `0 || 10` is `10`), `?.`.

Related boundary mechanic: **import elision** — a type-only import emits no JS, but a whole-module side-effect import (`import './x'`) is not elided. Prefer `import type { T }` / importing named types (and set `verbatimModuleSyntax`/`isolatedModules`, ts-project-config) so the compile-time/runtime split is explicit for your bundler.

## Anti-patterns to flag
- Trusting `await res.json()`, `JSON.parse`, `localStorage.getItem`, `process.env`, or form input as a **typed value** with no validation.
- A **hand-written validator** maintained separately from the type (they will drift) — derive the type from the schema instead.
- **Hand-writing** a type for an external API/format from sample data instead of generating it from the schema.
- Expecting a **runtime check** of an interface type — encode a discriminant/brand/validator in values.
- Reaching for **`enum`** or **`namespace`** where a standard ECMAScript feature (a string-literal union, an ES module) works.

**Source:** *Effective TypeScript* Items 3 (types are erased; can't check at runtime), 42 (types from schemas not samples), 71 (augmentation over monkey-patch), 72 (prefer ECMAScript features), 74 (validate external/untrusted data). *Programming TypeScript* Ch 3 (enums unsafe), Ch 9 (typesafe APIs via codegen, ORMs), Ch 11–12 (type declarations, import elision, generating/keeping types in sync).
