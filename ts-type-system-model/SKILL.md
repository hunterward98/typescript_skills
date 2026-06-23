---
name: ts-type-system-model
description: >-
  Consult BEFORE reasoning about any TypeScript assignability, type error, or "why does/doesn't this
  compile" question. This is the mental model every other TS skill assumes: types are SETS OF VALUES,
  typing is STRUCTURAL (not nominal), types live in a separate space from values, all types are ERASED
  at runtime, and inference WIDENS. Read this when an assignability error is confusing, when `instanceof`
  on an interface fails, when a value has "extra properties" but still type-checks, when a variable's
  type is wider/narrower than expected, or when function parameters accept a subtype but not a supertype.
---

# The TypeScript type-system mental model

If a type error or assignability rule is surprising, the cause is almost always one of the five facts below. Internalize these and most of TS stops being mysterious.

## The five facts at a glance
| Fact | Consequence |
|------|-------------|
| A type is a **set of values** (its domain) | "assignable to" = subset-of (or member-of); `never` = ∅; a literal = a one-element set; a union = a union of sets |
| Typing is **structural**, not nominal | A value with the right shape is accepted even with no declared relationship — and even if it carries EXTRA properties |
| Types and values occupy **separate spaces** | The same name can be a type and a value; `class`/`enum` create both; `typeof`/`this`/`&` mean different things in each space |
| Types are **fully erased** at runtime | You cannot test a type at runtime; `as` changes nothing at runtime; types have zero runtime cost |
| Inference **widens** | A literal becomes its base type unless you pin it with `const`/`as const`/`satisfies`/an annotation |

## 1. Types are sets of values
Think of every type as the set of values it permits. `boolean` = {true, false}; `42` (a literal type) = {42}; `never` = {} (the empty/bottom set); `unknown` = the universal set (top type). A union's domain is the union of its members' domains.

"`A` is assignable to `B`" means **A's set is a subset of B's** (for two types) or **the value is a member of the type** (for a value). The checker mostly tests subset relationships and almost never tests equality — which is exactly why writing tests *for your types* is awkward (see ts-generics-and-type-level).

Useful identities: `keyof (A & B)` = `keyof A | keyof B`; `keyof (A | B)` = `keyof A & keyof B`. And `A extends B` reads as "A is a subset of B."

⚠️ The set model assumes **immutable** values. `{x: number}` and `{readonly x: number}` have the same domain but behave differently; the fuller statement is "a type is a set of values *and the things you can do with them*." The checker is most effective on immutable data.

## 2. Typing is structural ("duck typing")
A function that wants a `{x: number; y: number}` accepts ANY value with those properties, declared relationship or not. This is the source of both TS's flexibility and its surprises:

```ts
interface Vector2D { x: number; y: number }
function length(v: Vector2D) { return Math.sqrt(v.x ** 2 + v.y ** 2) }

const namedVector = { x: 3, y: 4, name: 'origin-ish' };
length(namedVector); // ✓ accepted — structural typing, extra `name` is fine
```

Types are **open, not sealed**: a value assignable to your interface may carry properties you didn't declare. You cannot express a "sealed" object type directly. (The two consequences — useful for testing/decoupling, dangerous for catching mistakes — are why excess-property checking and brands exist; see ts-type-design and ts-classes-and-interfaces.)

This applies to classes too: an object literal of the right shape satisfies a class type even though the constructor never ran — *unless* the class has `private`/`protected` fields, which are the one nominal escape hatch (see ts-classes-and-interfaces).

## 3. Type space vs value space
Every symbol lives in exactly one of two spaces. After `:` or `as` you're in **type space**; after `=` you're in **value space**. Runtime operators (`instanceof`, `typeof` in an expression) act on **values**.

```ts
interface Foo { bar: number }      // a type
const Foo = { bar: 1 };            // an unrelated value with the same name

type T = typeof Foo;               // type space: T = { bar: number }
const x = typeof Foo;              // value space: x = "object" (runtime typeof)
```

`class` and `enum` introduce BOTH a type (the instance shape) and a value (the constructor/object). To index into a TYPE you must use brackets — `Foo['bar']`, never `Foo.bar` — and the index can be a union or primitive (`SomeTuple[number]`). Tokens that mean different things per space: `this`, `&`/`|`, `const`/`as const`, `extends`, `in`, `!`. A destructuring gotcha: `function f({a: string})` reads `string` as a *new variable name* (value space), not a type.

## 4. Everything is erased at runtime
`tsc` does two INDEPENDENT jobs: transpile, and type-check. Types never affect the emitted JS, so:
- **You can't check a TS type at runtime.** `x instanceof SomeInterface` fails (interfaces don't exist at runtime). Recover type info at runtime with a property check (`'x' in val`), a **discriminated union** (a literal `kind`/`type` tag), or a `class` (whose constructor is a real value). (See ts-narrowing-and-guards.)
- **`as` is not a cast.** `val as number` compiles to `val` unchanged — it asserts something already true and can lie. To actually convert a value, call a real function (`Number(val)`). (See ts-any-unknown-assertions.)
- **Types are zero-cost** at runtime (the only overhead is build time and any down-leveling `tsc` does for old targets).
- Code with type errors **still emits** by default (type errors behave like warnings) — set `noEmitOnError` and aim for zero errors at commit.

## 5. Inference widens — and assignability is variant
When you initialize without an annotation, TS must pick a set from one value, and it **widens**: `let s = 'x'` infers `string`, not `"x"`. Control it with `const` (keeps the literal for primitives), `as const` (narrowest, deep, read-only — and always safe, NOT a suspicious assertion), `satisfies T` (checks conformance, blocks widening, keeps precise keys), or an annotation. Details in ts-inference-and-annotations.

**Variance** governs which assignments are safe. In TS every complex type is **covariant** in its members (objects, arrays, function *return* types) — you can substitute a subtype — EXCEPT function **parameter** (and `this`) types, which are **contravariant** (you can substitute a *supertype*). That's why a function taking a narrower parameter is NOT assignable where a wider-parameter function is expected: calling it with the wider type would break. Enable `strictFunctionTypes` to get the safe contravariant checking (the legacy default is unsafely covariant). Variance is also why `T[]` is assignable to `readonly T[]` but not vice-versa.

## Anti-patterns to flag
- Reasoning about assignability as if TS were **nominal** (Java/C#/Scala). It's structural; shape is what matters.
- Expecting an `instanceof`/`typeof` check to distinguish two **interfaces** at runtime — they're erased. Use a discriminant.
- Treating `as` as a runtime conversion. It changes nothing at runtime.
- Being surprised that an object with **extra properties** type-checks. Types are open.
- Forgetting that a bare `let x = literal` **widened** the type, then being unable to assign it to a literal-union parameter.

**Source:** *Effective TypeScript* Items 1, 3, 4, 7, 8 (+ Item 48 on unsoundness, Item 20 on widening). *Programming TypeScript* Ch 2–3 (types as sets, structural typing) and Ch 6 (subtyping, variance, assignability, widening).
