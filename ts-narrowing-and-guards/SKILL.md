---
name: ts-narrowing-and-guards
description: >-
  Consult when refining a broad/union type to a specific one, when a `typeof`/`in`/`instanceof` check
  doesn't narrow the way you expect, when writing a custom type guard or assertion function, when a
  switch over a union should be exhaustive, or when narrowing "leaks" inside a callback. Covers
  control-flow narrowing (prefer it over `as`), the falsy and `typeof null` traps, discriminated unions,
  user-defined type guards (`x is T`) and assertion functions (`asserts`), `never`-based exhaustiveness,
  and keeping aliases consistent so narrowing survives. Read this before reaching for an assertion
  inside an `if`, or when a union member's type won't narrow.
---

# TypeScript narrowing & type guards

TS performs **flow-based type inference** (symbolic execution): as it reads your code, an `if`/`switch`/`?`/`||` plus a runtime check refines a value's type the way a human would. Lean on this instead of assertions — when you're tempted to write `as` inside a conditional, TS is usually already narrowing correctly and you'd be overriding it.

## Narrowing mechanisms at a glance
| Mechanism | Narrows by |
|-----------|-----------|
| Truthiness / null check (`if (x)`, `if (x != null)`) | removing falsy / nullish members |
| `typeof x === 'string'` | primitive type |
| `x instanceof C` | class instance (works because the class is a real value) |
| `'prop' in obj` | presence of a property |
| `Array.isArray(x)` and other built-in guards | the guarded type |
| A **literal discriminant** (`x.type === 'a'`) in a tagged union | the matching union member |
| A **user-defined guard** (`isFoo(x)` returns `x is Foo`) | the predicate's type |
| An **assertion function** (`assertFoo(x)` declares `asserts x is Foo`) | the asserted type, for the rest of the scope |

## The traps
- **`typeof null === 'object'`** — a `typeof x === 'object'` branch still includes `null`. Put the `=== null` check first.
- **Falsy values** — `if (!x)` with `x: string | number` still admits `0` and `""`. Test explicitly (`x == null`, or `x === ''`).
- Prefer `x != null` (loose) to catch BOTH `null` and `undefined` in one check.

## Discriminated unions (the workhorse)
Refinement does NOT automatically carry to non-discriminant fields across union members (a `UserMouseEvent | UserKeyEvent` keeps its union `target` because the value could be either). Add a literal **tag** and switch on it:

```ts
type Shape =
  | { kind: 'circle'; radius: number }
  | { kind: 'square'; side: number };

function area(s: Shape): number {
  switch (s.kind) {
    case 'circle': return Math.PI * s.radius ** 2;  // s narrowed to the circle member
    case 'square': return s.side ** 2;
  }
}
```

A good tag is in the same position in every case, a string literal, not generic, and unique. This is the same shape that recovers type info at runtime (ts-type-system-model) and that models Redux/`useReducer` actions.

## User-defined type guards and assertion functions
A plain `boolean`-returning function does NOT flow its refinement out of its own scope. Declare the return as a **type predicate** `x is T` so callers get the narrowing:

```ts
function isDefined<T>(x: T | undefined): x is T {
  return x !== undefined;
}
const justValues = maybes.filter(isDefined); // ✓ T[], not (T | undefined)[]
```

An **assertion function** narrows for the rest of the scope by throwing otherwise:

```ts
function assertIsString(x: unknown): asserts x is string {
  if (typeof x !== 'string') throw new Error('expected string');
}
assertIsString(input);
input.toUpperCase(); // input is `string` from here on
```

⚠️ A type guard / assertion function is **no safer than an assertion** — nothing checks that the body actually matches the predicate. Get the logic right.

## Exhaustiveness with `never`
To force a compile error when a new union member is added but unhandled, assign the "impossible" value to `never` in the default branch:

```ts
function area(s: Shape): number {
  switch (s.kind) {
    case 'circle': return Math.PI * s.radius ** 2;
    case 'square': return s.side ** 2;
    default:
      const _exhaustive: never = s; // ✗ compile error if a new kind is unhandled
      return _exhaustive;
  }
}
```

This is **totality** checking; `noImplicitReturns` and `noFallthroughCasesInSwitch` (ts-project-config) reinforce it. (`never` is the bottom type — the empty set — which is why only an unreachable value is assignable to it.)

## Keep aliases consistent so narrowing survives
An alias is a second reference to the same value; narrowing tracks the reference you actually test. **Golden rule: if you introduce an alias, use it consistently.**

```ts
// ✗ refining polygon.bbox does NOT refine `box`
const box = polygon.bbox;
if (polygon.bbox) { /* box is still possibly undefined */ }

// ✓ destructure and check the same name
const { bbox } = polygon;
if (bbox) { const { x, y } = bbox; }
```

Two more flow facts: narrowing is INVALIDATED inside a **deferred callback** (TS can't prove the value wasn't reassigned before the callback runs — `if (typeof o.val === 'number') setTimeout(() => o.val.toFixed())` errors, correctly). And `Map.has(k)` doesn't narrow `Map.get(k)` — read once (`const v = m.get(k); if (v !== undefined)`) instead of `if (m.has(k)) m.get(k)`. Trust refinements on **local variables** more than on properties; pass a `readonly` view if you need to be safe against side effects.

## Anti-patterns to flag
- Reaching for `as` inside an `if` where a `typeof`/`in`/`instanceof` check would narrow correctly.
- An `object`/`!x` check that forgets `null` (`typeof null`) or `0`/`""` (falsy trap).
- A `boolean`-returning helper used as a guard — it won't narrow without an `x is T` return.
- A `switch` over a union with **no `never` exhaustiveness check**, so adding a member silently compiles.
- Narrowing a **property** then reading it inside a callback and being surprised it widened back.
- Introducing an **alias** and checking a different reference than you use.

**Source:** *Effective TypeScript* Items 22 (narrowing; guards; `x is T`), 23 (consistent aliases), 59 (exhaustiveness with `never`). *Programming TypeScript* Ch 6 (refinement, discriminated-union tag rules, totality, user-defined type guards) and Ch 7 (assertion-style handling).
