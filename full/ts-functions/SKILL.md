---
name: ts-functions
description: >-
  Consult when designing a function's signature: choosing whether to type the whole function expression,
  using call signatures, deciding default vs optional parameters, typing `this`, modeling a return type
  that depends on the argument (conditional/union return vs overloads), variadic functions via tuples,
  and replacing many positional parameters with an options object. Read this before writing a function
  with several same-typed parameters, before adding a function overload, or when several functions share
  one signature.
---

# TypeScript functions

## Defaults at a glance
| Situation | Default |
|-----------|---------|
| Several functions share one signature | Type the whole **function expression** with a named function type |
| A parameter that's sometimes omitted | A **default value** (drop the `?`) over an optional param |
| Return type depends on the argument | A **conditional / union return**; reach for overloads only if that can't express it |
| Many positional parameters (esp. same type) | A single **options object** |
| Variadic with a typed arg list | A **rest parameter typed as a tuple** |
| `this` used in a non-method function | Declare **`this` as the first parameter** (or avoid `this` outside methods) |

## Type whole function expressions when signatures repeat
When several functions share a shape, factor a function *type* and apply it to the whole expression — params get inferred and the return type is enforced:

```ts
type BinaryFn = (a: number, b: number) => number;
const add: BinaryFn = (a, b) => a + b;   // a, b inferred as number; must return number
const sub: BinaryFn = (a, b) => a - b;
```

You can also match an existing function's signature with `typeof`: `const checkedFetch: typeof fetch = async (input, init) => { … }` infers the params AND guarantees the return type matches (catching, e.g., a `return new Error()` where you meant `throw`). To match the params but change the return, use `Parameters<typeof fetch>`. Don't over-apply this — a single standalone function with a unique signature is fine as a plain declaration; factor a function type only when *many* functions share it.

A **call signature** is the type of a function (`(a: number) => number`, or the full form `{ (a: number): number }`); parameter names there are documentation only. A call signature is type-level: it can express param/`this`/return/rest/optional types but NOT default values (those live in the implementation), and it requires an explicit return-type annotation. (The bare `Function` type is a useless catchall — avoid it, like `object` for objects.)

## Default parameters over optional parameters
Prefer a default value to an optional `?` param: the type is inferred from the default, the parameter need not be last, and you avoid the "forgot to handle `undefined`" branch. (Optional params must come after required ones.) Use **rest parameters** (`...nums: number[]`) for variadics — the legacy `arguments` object is typed `any` and unsafe.

## Returns that depend on the argument: conditional/union over overloads
This is the one place the two books differ, and the modern guidance (Vanderkam) wins:

**Overloads** let you declare multiple call signatures for one implementation. But the caller sees the **union** of the overloads, and from the implementation side you must hand-write a single combined signature (not inferred, not visible to callers) and refine inside it. Two problems: an overload-based function often returns a union the caller must then narrow, and **overloads don't distribute over union inputs**.

```ts
// ✗ overloads — caller passing `string | number` gets clumsy results, must narrow
function double(x: number): number;
function double(x: string): string;
function double(x: any) { return x + x; }

// ✓ a conditional type expresses "the return depends on the argument" directly
function double<T extends string | number>(x: T): T extends string ? string : number;
function double(x: any) { return x + x; }
```

So: prefer a **conditional or union return type** for "the return type depends on the argument." If you must use overloads (e.g. modeling a JS API with genuinely distinct call forms, like `document.createElement`), order them most-specific-first (the catchall `(tag: string): HTMLElement` last) and keep the implementation signature as SPECIFIC as possible so you need less refinement inside.

## Type `this` (or avoid it)
In JS, `this` is defined for every function and its value depends on HOW the function is called — fragile. Many teams ban `this` outside class methods (a lint rule). When you do need it, declare `this` as the function's **first parameter** (it's reserved, not a real argument): `function render(this: Widget) { … }`. Enable `noImplicitThis` (in `strict`; it doesn't cover classes/object methods).

## Variadic via tuples; options object over many params
Model a variadic call's argument list as a **tuple** through a rest parameter so arity and types are enforced:

```ts
function call<T extends unknown[], R>(f: (...args: T) => R, ...args: T): R {
  return f(...args);   // T is inferred as the tuple of args; wrong count/types error
}
```

Replace a pile of positional parameters with a single **options object** — `drawRect(25, 50, 75, 100, 1)` is unreadable and, since every arg is `number`, the checker can't catch a reordering; `drawRect({ x, y, width, height, opacity })` is self-documenting and checkable. Refactor any function past ~3–4 params (a `max-params` lint helps); with same-typed params even two can be risky. Exceptions: commutative args (`max`) and a genuinely natural order (`slice(start, stop)`).

## Anti-patterns to flag
- Repeating the same signature across many functions instead of factoring a **function type**.
- An **optional `?` parameter** where a default value would be cleaner and safer.
- **Overloads** for a return that depends on the argument, where a conditional/union return is clearer (and an overload set whose impl signature is `any`).
- Several **same-typed positional parameters** the checker can't protect — use an options object or distinct types.
- The legacy **`arguments`** object instead of a typed rest parameter.
- Using **`this`** in a free function without typing it (or at all, outside methods).

**Source:** *Effective TypeScript* Items 12 (type whole function expressions), 38 (avoid repeated same-typed params), 52 (prefer conditional types to overloads), 62 (rest params as tuples), 69 (type `this`). *Programming TypeScript* Ch 4 (declarations, default vs optional params, rest params, call signatures, contextual typing, overloads, polymorphism, typing `this`, generic arity via tuples).
