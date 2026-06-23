---
name: ts-generics-and-type-level
description: >-
  Consult when writing or reviewing a generic function/type, or doing type-level programming (mapped,
  conditional, `infer`, template-literal types, the built-in utility types). Covers thinking of generics
  as constraints, the golden rule (a type parameter must appear at least twice), bounded polymorphism,
  controlling conditional-type distribution, when to STOP doing type-level work and reach for codegen or
  a validator, creating extra inference sites with classes/currying, and why return-only generics are
  unsafe. Read this before adding a `<T>`, writing a mapped/conditional type, or when a generic "isn't
  inferring" the way you expect.
---

# TypeScript generics & type-level programming

A generic is a function *from types to types* — and like a value-level constraint (`n: number`), a type parameter **constrains** a type to be the same everywhere it appears. Use generics to keep code general and terse, but don't reach for type-level cleverness when a simpler tool (or a runtime validator) would do.

## Rules at a glance
| Rule | Why |
|------|-----|
| A type parameter must appear **at least twice** (the golden rule) | If it appears once, it isn't relating anything — it's a disguised assertion |
| Generic inference is **all-or-nothing** per call | Specify every type arg or none; TS infers only from arguments |
| Bound a generic (`T extends X`) to **read** its members and **preserve** the caller's subtype | An unbounded `T` can't be inspected |
| Conditional types **distribute** over unions | Wrap in a 1-tuple (`[T] extends [U]`) to STOP distribution |
| When the type gets too hard, **stop** | Reach for codegen or `unknown` + a runtime validator |

## The golden rule of generics
If a type parameter appears only **once** in a signature, it isn't establishing a relationship between two things — it's effectively an `any` in disguise:

```ts
// ✗ K appears once — this is a disguised assertion; callers can claim any return type
declare function get<T>(obj: any, key: string): T;

// ✓ each parameter relates inputs to the output; the return is forced
declare function get<O extends object, K extends keyof O>(obj: O, key: K): O[K];
```

A **return-only generic** (one that appears only in the return position) is unsafe for the same reason — the caller picks the type and TS can't check it. Generic inference is also all-or-nothing: you either let TS infer every type argument from the call's *arguments*, or you write them all explicitly. (TS infers from arguments only — `new Promise(res => res(45))` infers `{}` because `res`'s call isn't an argument; annotate `new Promise<number>(…)`.)

## Bounded polymorphism (preserve the caller's type)
`T extends SomeShape` puts an upper bound on `T` so you can (a) read its members inside the function and (b) return the caller's *exact* subtype rather than collapsing to the bound:

```ts
function setColor<T extends { color: string }>(thing: T, color: string): T {
  return { ...thing, color };   // returns the precise input type, not just {color}
}
```

Multiple constraints → extend the intersection (`T extends HasId & HasName`). Model arity with a tuple bound (`<T extends unknown[]>`, see ts-functions).

## The type-level toolbox
- **Mapped types** `{ [K in keyof T]: … }` — the type-level loop. Add/remove modifiers with `?`, `readonly`, and the minus operator (`-?`, `-readonly`). A `K in keyof T` form is "homomorphic" — it preserves `readonly`/`?` and passes primitives through unchanged.
- **Conditional types** `T extends U ? X : Y` — a type-level ternary; nestable.
- **`infer`** — capture a type inside a condition: `type ElementOf<T> = T extends (infer E)[] ? E : never`. Declaring the variable up front instead would force the caller to pass it, defeating the purpose.
- **Template-literal types** — `` `get${Capitalize<K>}` `` for string-shaped types and key transforms; the precise tool for "constrained but infinite" string sets (e.g. `http:`-prefixed) that ts-type-design says shouldn't be bare `string`.
- **`keyof` / indexed access** — `keyof T`, `T[K]`, `T[number]` (array element type). Use bracket access for types, always.
- **Built-in utility types — reach for these before hand-rolling:** `Partial`, `Required`, `Readonly`, `Pick`, `Omit`, `Record`, `Exclude`, `Extract`, `NonNullable`, `Parameters`, `ReturnType`, `ConstructorParameters`, `InstanceType`.

## Controlling distribution
A conditional type **distributes** over a union member-by-member:

```ts
type ToArray<T> = T extends unknown ? T[] : never;
type A = ToArray<string | number>;   // string[] | number[]  (distributed)
```

That's usually what you want (it's how `Exclude<T, U> = T extends U ? never : T` works). To PREVENT distribution and compare the whole union at once, wrap both sides in a one-tuple:

```ts
type IsExactlyString<T> = [T] extends [string] ? true : false;
type B = IsExactlyString<string | number>;  // false (no distribution)
```

## Creating extra inference sites
Generic inference is all-or-nothing per function, so `fetchAPI<MyAPI>(path)` fails ("expected 2 type arguments") when you want to fix one parameter and infer another. Add a second binding site:
- A **class** — fix the param at `new`, infer the rest at the method: `new ApiFetcher<MyAPI>().fetch(path)`. Best when several methods share the parameter.
- **Currying** — `fetchAPI<MyAPI>()(path)`; each call infers fresh params. Its edge: the implementation body creates a scope for **local type aliases** that a class/declaration can't.

## Know when to stop
Type-level programming has a complexity ceiling. If a type becomes unreadable, slow to compile, or impossible to get accurate, **stop** and either generate types from a schema (ts-runtime-boundary) or accept a broad type and validate at runtime (`unknown` + a validator). Remember "imprecise beats inaccurate" (ts-type-design). Because the checker tests subset relations and rarely equality, type-level code is also hard to test — write *type tests* (e.g. assignability assertions or `expect-type`-style helpers) for anything non-trivial, and prefer tail-recursive forms for deep recursive types.

## Anti-patterns to flag
- A type parameter that appears **once** (golden-rule violation) — especially a **return-only** generic; it's a disguised `any`.
- Hand-rolling a mapped/conditional type where a **built-in utility** (`Pick`/`Omit`/`Partial`/`ReturnType`/…) already does it.
- An unbounded `T` you then try to **read members off** — add an `extends` bound.
- A conditional type that **distributes** when you wanted the whole union (or vice-versa) — control it with `[T] extends [U]`.
- Pushing type-level cleverness **past the point** of readability/compile speed instead of generating types or validating at runtime.
- Specifying *some* generic arguments and expecting the rest to infer — it's **all or nothing**; create a new inference site (class/currying) instead.

**Source:** *Effective TypeScript* Ch 6 — Items 50 (generics as functions between types; built-ins), 51 (the golden rule), 52 (conditional types), 53 (controlling distribution), 54 (template-literal types), 55 (type tests) — plus Item 28 (inference sites via classes/currying). *Programming TypeScript* Ch 4 (polymorphism, bounded polymorphism, generic inference/defaults, arity) and Ch 6 (keyof/indexed access, mapped types + modifier operators, conditional & distributive types, `infer`, built-in utilities).
