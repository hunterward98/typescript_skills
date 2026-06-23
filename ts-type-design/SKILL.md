---
name: ts-type-design
description: >-
  Consult whenever you DESIGN or REVIEW a type, interface, model, API shape, or domain object — the
  highest-leverage TS skill. Covers making illegal states unrepresentable, preferring unions of
  interfaces over interfaces with union-typed fields, choosing `interface` vs `type` vs (avoiding)
  `enum`, pushing null to the perimeter, preferring precise types over bare `string`, limiting optional
  properties, being liberal in inputs and strict in outputs, deriving types instead of repeating them,
  and the "imprecise beats inaccurate" rule. Read this before adding a field, an optional property, a
  union, an enum, or a `string`-typed property, or when a type can represent contradictory states.
---

# TypeScript type design

The central idea of both books: **a well-designed type makes illegal states impossible to express, so whole classes of bugs can't compile.** Spend effort here; it pays off everywhere downstream.

## Defaults at a glance
| Situation | Default | Reach for the alternative when… |
|-----------|---------|--------------------------------|
| Modeling distinct states/cases | a **discriminated union** (one interface per case + a literal tag) | — |
| Object shape | **`interface`** | you need a union, tuple, mapped, or conditional type → `type` |
| A fixed set of named values | a **union of string literals** | (almost never use `enum` — both books) |
| A value that may be absent | push `null`/`undefined` to the **perimeter** (group it) | — |
| Free-form text that's really constrained | a precise type (`Date`, a literal union, `keyof T`, a brand) | the set truly is arbitrary text |
| Inputs vs outputs | broad input type, **narrow/canonical output type** | — |
| Two types share fields | **derive** one from the other (`Pick`/`Omit`/indexing/`extends`) | — |
| Can't model precisely | use an **imprecise** type (`unknown`/broad) | never use an *inaccurate* one |

## 1. Prefer types that only represent valid states (THE principle)
A type that can hold contradictory data forces every consumer into defensive, buggy code.

```ts
// ✗ can be loading AND errored AND have content simultaneously
interface State { isLoading: boolean; error?: string; pageText?: string }

// ✓ exactly one valid state at a time — consumers become a clean switch
type State =
  | { status: 'loading' }
  | { status: 'error'; error: string }
  | { status: 'success'; pageText: string };
```

The valid-states version is often several times longer; that's the right trade. When designing, deliberately include only the values that represent valid states (the *Effective TypeScript* Air France 447 example: two independent stick angles can't be averaged sensibly; one linked value makes the bad function unwriteable).

## 2. Prefer unions of interfaces to interfaces with union-typed fields
An interface whose *properties* are unions permits invalid combinations:

```ts
// ✗ allows layout:'fill' with paint of a 'line' — an impossible mix
interface Layer { layout: FillLayout | LineLayout; paint: FillPaint | LinePaint }

// ✓ each valid pairing is one interface; the union can't mix them
type Layer =
  | { type: 'fill'; layout: FillLayout; paint: FillPaint }
  | { type: 'line'; layout: LineLayout; paint: LinePaint };
```

The dominant form is the **tagged / discriminated union**: a literal discriminant (`type`/`kind`) the checker narrows on in `if`/`switch`. A good tag is in the same position in every case, typed as a string literal, not generic, and unique per case. Without a tag you'd litter the code with assertions. If two optional fields are actually linked ("both or neither"), that's the tell — group them into one object or model them as a union.

## 3. `interface` vs `type` vs `enum`
**`interface` vs `type`** (both books agree): default to `interface` for object shapes; reach for `type` when you need something only `type` can do — a union, a tuple (`type Pair = [a: number, b: number]`), or mapped/conditional types. `interface extends` gives *more* error-checking than `&` (an incompatible override errors with `extends`, silently produces an unusable type with `&`). Only `interface` supports **declaration merging** — use `interface` in `.d.ts` so consumers can augment. Don't prefix names with `I`/`T`.

**Avoid `enum`** (both books, emphatically):
- Numeric enums allow **reverse lookup** and `Color[6]` returns `string` even when index 6 doesn't exist.
- **Every `number` is assignable to a numeric enum** — `flip(12)` type-checks. "One pesky numeric value makes the whole enum unsafe."
- `const enum` removes reverse lookup but **inlines values**, which breaks across compilation boundaries (never publish one).

```ts
// ✗ enum RecordingType { Studio, Live }   // numeric → unsafe; Studio is just 0
// ✓ a union of string literals: safe, no runtime code, attach docs, autocompletes
type RecordingType = 'studio' | 'live';
```

## 4. Push null/undefined to the perimeter
Avoid *implicit* relationships ("if A is non-null then B is non-null") — they confuse readers and the checker. Make a value fully null or fully non-null.

```ts
// ✗ min and max can independently be undefined — 4 states leak everywhere
function extent(nums: number[]): [number | undefined, number | undefined] { /* … */ }

// ✓ one check unlocks both
function extent(nums: number[]): [number, number] | null { /* … */ }
```

For classes, prefer a fully non-null class built by a `static async init()` that waits for all data, rather than nullable fields that force every method to handle 4 states. Don't replace nullable fields with Promises (that forces every method async). And don't put `null`/`undefined` at the **top level of a type alias** (`type User = {...} | null` is ambiguous) — write `User | null` at the use site instead.

## 5. Prefer precise alternatives to `string`
`string`'s domain is enormous, so "stringly typed" code hides bugs (a misformatted date, `'Studio'` vs `'studio'`, two reversed string args accepted silently). Use a `Date` for dates, a string-literal union for finite sets, and `keyof T` for "a property name of T" — then narrow with `K extends keyof T` so the return is the exact `T[K]`, not the broad `T[keyof T]`. `string` misused has the same failure mode as `any`. (Infinite-but-constrained string sets → template-literal types, see ts-generics-and-type-level.)

## 6. Limit optional properties; be liberal in, strict out
**Optional properties** multiply states (N optionals = 2^N combinations) and let you silently forget to pass one. A "default is X" comment is a smell — the real default gets scattered as `?? X` at every read. For backward-compat, **split** the type: an `InputConfig` (optional fields) for un-normalized input + a `Config` (required) for use, with one `normalize()` that centralizes defaults. Think twice before adding any optional field.

**Postel's law** (liberal inputs, strict outputs): outputs should be a specific *canonical* form; inputs can be a looser form (`CameraOptions extends Omit<Partial<Camera>, 'center'>`). A parameter you only iterate → `Iterable<T>` (broadest), not `T[]`.

## 7. Don't repeat type information; distinct types for special values
**DRY for types:** name repeated shapes; `extends` or `&` to share fields; index into a type (`State['userId']`); use mapped types and the built-ins (`Pick`, `Partial`, `Omit`, `ReturnType`, `Parameters`) — these are "functions at the type level." Derive types from a single source of truth rather than hand-copying. But **don't over-DRY**: same characters ≠ same concept; if a shared type is hard to *name*, it's probably a premature abstraction ("duplication is far cheaper than the wrong abstraction").

**Special values:** never use an in-band sentinel of the same type (`indexOf` returning `-1`; a `-1` price for "unknown"). Give the special case a **distinct type** (`number | null`) so the checker forces you to handle it. An in-band sentinel is a local opt-out of `strictNullChecks`.

## 8. Imprecise beats inaccurate; name with the domain
Precision is good, but an **inaccurate** type is worse than an imprecise one — the "uncanny valley of type safety" (typing GeoJSON position as `[number, number]` is too precise — a 3rd elevation element is legal — and breaks users, forcing `as any`). Rule: **if you can't model it accurately, leave the gap as `unknown`/broad rather than modeling it wrong.** Watch error messages and autocomplete (DX is part of correctness).

**Name types with the language of your problem domain** (`ConservationStatus`, `KoppenClimate`), use domain terms accurately, make every naming distinction meaningful (same concept → same word), avoid vague names (`data`, `info`, `thing`, `entity`), and name things for what they ARE, not their implementation. Don't restate types in comments or names — except units (`timeMs`, `temperatureC`); the type-safe version of units is a brand (ts-classes-and-interfaces).

## Anti-patterns to flag
- A type that can represent a **contradictory** state (loading + error + data).
- An interface with several **union-typed fields** that allow impossible combinations — split into a tagged union.
- An **`enum`** where a string-literal union would do.
- **Independent** `| undefined` fields that are actually linked — group them; push null to the perimeter.
- Bare **`string`**/`number` where a literal union, `Date`, `keyof T`, or a brand is meant.
- A **sentinel** value (`-1`, `''`) of the same type as valid data.
- Repeating a shape by hand instead of **deriving** it — or over-abstracting unrelated shapes into one fake base type.
- Modeling something **inaccurately** to look precise, instead of leaving it broad.

**Source:** *Effective TypeScript* Ch 4 — Items 29 (valid states), 30 (liberal/strict), 31 (don't repeat in docs), 32–33 (null in aliases / push to perimeter), 34 (unions of interfaces), 35 (precise > string), 36 (distinct special-value types), 37 (limit optionals), 38–39 (params/unify), 40 (imprecise > inaccurate), 41 (domain naming), 42 (types from data) — plus Items 13 (`type` vs `interface`), 15 (DRY), 72 (avoid enums). *Programming TypeScript* Ch 3 (enums are unsafe — avoid) and Ch 6 (discriminated unions, good-tag rules).
