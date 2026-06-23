---
name: ts-inference-and-annotations
description: >-
  Consult when deciding WHERE to put type annotations vs letting TS infer, when an inferred type is
  wider or narrower than you want, when a value loses its literal type after being extracted into a
  variable, or when building up an object/array. Covers the rule "infer locals, annotate boundaries",
  controlling widening with `as const`/`satisfies`, contextual typing of callbacks, evolving types, and
  constructing objects all at once. Read this before annotating a local variable, before reaching for
  `as`, or when a function argument errors only after you refactored an inline value into a variable.
---

# TypeScript inference & annotations

Experienced TS developers write **few** annotations. The skill is knowing the small set of places where an annotation earns its keep, and letting inference do the rest.

## The rule, at a glance
| Location | Annotate? |
|----------|-----------|
| Local variable in a function body | **No** — let TS infer (it's often more precise, and survives refactors) |
| Function/method **parameters** | **Yes** (except a default value or a typed-library callback) |
| Function **return type** | Usually no, but **yes** for public APIs, multi-return functions, or to think contract-first |
| **Object literal** | **Yes** — turns on excess-property checking, reports errors at the definition |
| Destructured binding | Can't annotate *inside* the destructure (it's value space) — annotate the whole pattern |

## Infer locals, annotate boundaries
Don't annotate what TS can infer. `let x = 12` is better than `let x: number = 12`: less noise, and inference is often *more precise* (`const axis = 'y'` is type `"y"`, whereas `: string` throws away safety). Annotated locals also break gratuitously when an upstream type changes; inferred ones just follow along.

The ideal: **annotate signatures, infer bodies.** Annotate parameters (so callers are checked) but omit annotations on locals.

**Still annotate when:**
- It's an **object literal** — the annotation enables excess-property checking and reports a typo at the definition site rather than at some distant use.
- It's a **return type** — to stop an implementation mistake from leaking out to callers (especially on a public API or a function with several `return`s), and to think about the contract first (TDD-like; Cherny calls this type-driven development — sketch the signature before the body).

## Controlling widening: `const`, `as const`, `satisfies`
Initializing without an annotation forces TS to *widen* one value into a set, and it can guess "wrong" (see ts-type-system-model). Tools to control it, in increasing strength:
- **`const`** keeps a primitive's literal type (`const x = 'x'` is `"x"`), but objects/arrays are still widened (each property is treated like `let`).
- **`as const`** — the narrowest, deepest, read-only inference; **always safe**, NOT a suspicious assertion. `{x: 1} as const` is `{readonly x: 1}`; `[1, 2, 3] as const` is `readonly [1, 2, 3]`.
- **`satisfies T`** — checks the value conforms to `T` AND blocks widening, while KEEPING the precise keys. Better than an annotation (which would lose the precise keys, so a typo in a key wouldn't error) and better than `as const` (which can be too read-only); it reports the error at the definition.

```ts
type RGB = [number, number, number];
const palette = {
  red:  [255, 0, 0],
  green:[0, 255, 0],
} satisfies Record<string, RGB>;
palette.red;   // still the precise key — autocompletes; a typo like palette.rd errors
// vs `const palette: Record<string, RGB> = …` which would forget the specific keys
```

## Contextual typing (and how extracting a variable breaks it)
TS infers from a value AND its **context**. Pulling a value out into a separate variable loses that context — the single most common "why does this suddenly error" cause:

```ts
type Language = 'JavaScript' | 'TypeScript' | 'Python';
function setLanguage(lang: Language) { /* … */ }

setLanguage('JavaScript');               // ✓ inline literal gets the context
let lang = 'JavaScript';                 // inferred as `string` — context lost
setLanguage(lang);                       // ✗ string not assignable to Language
// fixes: `let lang: Language = 'JavaScript'`  or  `const lang = 'JavaScript'`
```

The same loss hits tuples (annotate or use `as const`, but the cleanest fix is often making the *parameter* `readonly [number, number]`), objects (annotate / `as const` / `satisfies`), and **callbacks** — a callback written *inline* gets its parameter types from context, but a separately-declared `function f(n)` gets an implicit-any error. Prefer inlining; otherwise annotate the parameters or type the whole function (ts-functions).

## Evolving types (the one exception)
A variable initialized to `null`, `undefined`, or `[]` is allowed to **evolve** rather than just narrow. `const nums = []` is `any[]` and becomes `number[]` after `nums.push(n)`; it can differ across branches. This isn't the dangerous `any` — it's only `any` while you write to it, reading before it's set is an error, and it doesn't spread. ⚠️ It does NOT evolve through a function call — a `forEach(x => nums.push(x))` breaks it (prefer `for-of`, or better, build with `map`).

## Construct objects all at once
A type generally can't change after creation, so build objects in one expression:

```ts
// ✗ const pt = {}; pt.x = 3; pt.y = 4;   // error: can't assign unknown props to {}
const pt = { x: 3, y: 4 };                 // ✓ build it whole
const withId = { ...pt, id: 'a1' };        // ✓ combine with spread, not multi-step Object.assign
```

Use spread to combine and to add properties conditionally (`{...base, ...(cond ? {extra} : {})}` makes `extra` optional). Prefer functional constructs (`map`/`filter`/`flat`/Lodash) over hand-rolled loops — their type declarations carry types through, so you avoid manual annotations.

## Anti-patterns to flag
- Annotating **local variables** that TS could infer (noise + brittleness + sometimes lost precision).
- Extracting an inline value into a `let` and being surprised it **widened** out of a literal union — annotate or use `const`/`satisfies`.
- Using an **annotation** where `satisfies` would keep the precise keys.
- A **separately-declared callback** that errors with implicit-any — inline it or annotate its params.
- Building an object **field-by-field** (`{}` then assignments) instead of all at once.
- Treating `as const` as a risky assertion — it's safe and often exactly what you want.

**Source:** *Effective TypeScript* Items 18 (avoid inferable annotations), 19 (different variables for different types), 20 (widening; `const`/`as const`/`satisfies`), 21 (objects all at once), 24 (context in inference), 25 (evolving types), 26 (functional constructs). *Programming TypeScript* Ch 3 (inference, `const` narrowing, `as const`), Ch 4 (contextual typing, type-driven development).
