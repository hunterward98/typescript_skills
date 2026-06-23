---
name: ts-any-unknown-assertions
description: >-
  Consult when you're about to use `any`, a type assertion (`as`), a non-null assertion (`!`), or a
  definite-assignment assertion — i.e. any time you're escaping the type checker. Covers why `unknown`
  is almost always the right choice over `any`, why annotations beat assertions, how to localize and
  comment the unsafe parts, the `as unknown as T` double-assertion escape hatch, non-null `!` vs optional
  chaining, and definite-assignment `!`. Read this before silencing a type error with `as` or `any`, or
  when typing a value whose type you genuinely don't know yet (parsed JSON, `catch` bindings).
---

# `any`, `unknown`, and assertions — containing unsafety

The type system is *gradual* (add types incrementally) and *optional* (you can disable the checker); `any` is what enables both, which is exactly why it's dangerous. The skill is choosing the **least-unsafe** escape and **localizing** it.

## Decision order at a glance
| You want to… | Use | Not |
|--------------|-----|-----|
| Type a value whose type you don't know yet | **`unknown`** + narrowing | `any` |
| Tell TS a value conforms to a type | an **annotation** (`const x: T = …`) | an assertion (`x as T`) |
| Assert you know better than TS (DOM, etc.) | `as T` **with a comment**, narrowest scope | a blanket `any` |
| Bridge two unrelated types | `x as unknown as T` (explicitly suspicious) | `x as T` (won't compile) or `any` |
| Say a nullable value is present here | `!` (last resort) or, better, a guard | scattering `any` |

## Why `any` is the problem — and `unknown` the fix
`any` disables type safety entirely: it lets you break a function's input/output contracts, kills autocomplete and rename-refactoring, masks bugs during refactors, hides your type design, and erodes the whole team's trust in the types. **Avoid it when you can.**

`unknown` is the top type — every value is assignable to it — but TS won't let you DO anything with an `unknown` until you **narrow** it (`typeof`/`instanceof`/a guard). It's never inferred (you annotate it). That's the whole point: it forces a check at the boundary instead of letting unsafe access spread.

```ts
function parse(json: string): unknown {        // ✓ not `any`
  return JSON.parse(json);
}
const data = parse(input);
// data.name              // ✗ won't compile — must narrow first
if (data && typeof data === 'object' && 'name' in data) {
  /* now safe to use data.name */
}
```

## Annotations over assertions
`const x: T = value` is an annotation — it *verifies* conformance and turns on excess-property checking. `value as T` is an assertion — it *silences* the checker, claims you know better, and catches neither missing nor excess properties (`{} as Person` doesn't error). **Prefer annotations.** (For an arrow function returning an object, annotate the *return* type: `(name): Person => ({ name })` — the parens matter.)

Only assert when you genuinely know more than TS can (e.g. a concrete DOM element type the checker can't see), keep the assertion in the **narrowest possible scope**, and **comment why it's valid**.

## The mechanics of assertions
An assertion can only convert between "comparable" types (a non-empty intersection / a subtype relationship). `personValue as HTMLElement` errors because their intersection is `never`. The explicit escape hatch is the **double assertion** `x as unknown as T` (every type is assignable to `unknown`), which signals "I'm doing something suspicious." "Cast" is a misleading word: a TS assertion is erased and never changes a value at runtime — it asserts something already true (or lies). `as const` is the exception — it's a const-context, not a suspicious assertion, and is always safe.

## Non-null `!` and definite-assignment `!`
The suffix **`!`** asserts a value isn't `null`/`undefined` (`T | null | undefined` → `T`). It compiles to nothing and throws at runtime if you're wrong — so use it only when you truly know, otherwise use a real check:
- Prefer **optional chaining** `a?.b` (a real runtime null check) when an absence is genuinely possible.
- If you find yourself sprinkling `!` everywhere, that's the signal to **refactor** — usually by splitting into a union of shapes and narrowing with `in` (push null to the perimeter, ts-type-design), which also makes the narrowing survive into callbacks.

The **definite-assignment assertion** `let userId!: string` promises TS the variable is assigned before it's read (for cases the checker can't see, like a field populated by a side-effecting call). Frequent use is also a refactor smell.

## Track your unsafety
- Hide a necessary unsafe assertion *inside* a well-typed function so its signature stays honest, rather than leaking `any` to callers.
- A **return-only generic** is a disguised assertion — see ts-generics-and-type-level.
- Watch your type coverage; treat each `any`/`as`/`!` as a small debt with a comment explaining why it's owed.

## Anti-patterns to flag
- Reaching for **`any`** where `unknown` + a narrow would work.
- Silencing an error with **`as`** where an annotation would actually verify the value.
- A bare **`x as T`** between unrelated types (or to "fix" a real mismatch) instead of the explicit `as unknown as T` — or better, fixing the type.
- **`!`** used routinely instead of optional chaining or a guard — a sign null should be pushed to the perimeter.
- An assertion with **no comment** explaining why it's safe.
- A function that takes/returns `any`, **infecting** every caller.

**Source:** *Effective TypeScript* Items 5 (limit `any`), 9 (annotations over assertions; non-null `!`; `as unknown as T`; "cast" is misleading), 46 (`unknown`). *Programming TypeScript* Ch 3 (`any` vs `unknown`) and Ch 6 (type assertions, non-null assertions, definite-assignment assertions).
