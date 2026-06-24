---
name: ts-classes-and-interfaces
description: >-
  Consult when deciding whether to use a class at all, choosing between implementing an interface and
  extending an abstract class, designing class hierarchies, or simulating nominal/opaque types. Covers
  preferring plain data + functions unless you need instances/identity/encapsulation, why classes are
  structurally typed (and how `private`/`protected` give nominal behavior), interface vs type vs abstract
  class, `implements`, polymorphic `this` return types, mixins, the decorator caveat, real privacy with
  `#fields`, and brands for nominal types. Read this before adding a class, an abstract base, an
  `implements` clause, or a decorator, or when two distinct ID/string types are being confused.
---

# TypeScript classes & interfaces

Classes are useful, but they're not the default unit of structure in TS — plain data and functions often are. And TS classes behave differently from Java/C#/Scala classes in ways that surprise people.

## Defaults at a glance
| Situation | Default | Use the alternative when… |
|-----------|---------|---------------------------|
| Grouping data + behavior | plain object/`type` + functions | you need instances, identity, lifecycle, or real encapsulation → a class |
| "This class is a T" (a shape) | **`implements` an interface** (compile-time only) | — |
| Sharing an implementation across classes | **extend an abstract class** (emits real JS) | — |
| Object shape | **`interface`** | you need a union/tuple/mapped/conditional type → `type` |
| Real runtime privacy | **`#field`** (ECMAScript private) | a compile-time-only marker suffices → `private` |
| Distinguishing two same-underlying types | a **brand** | — |

## Reach for a class only when you need what a class gives
Use plain data + functions by default. Choose a class when you need instances with **identity**, encapsulated **state/invariants**, a **lifecycle**, or runtime `instanceof` checks (a class introduces a real value, so `instanceof` works — see ts-type-system-model). Otherwise a `type`/`interface` plus functions is simpler, easier to test, and easier to make immutable.

## Classes are structurally typed (the big surprise)
A class type is satisfied by ANY value of the right shape — even a plain object literal — because TS is structural; the constructor need not have run:

```ts
class User { constructor(public id: string, public name: string) {} }
function greet(u: User) { return `hi ${u.name}` }
greet({ id: '1', name: 'Ada' }); // ✓ accepted — structural typing
```

The **one nominal escape hatch**: a class with `private` or `protected` fields is only satisfied by an actual instance (or subclass), not by a same-shaped object. (See brands below for nominal typing without a class.)

## Visibility, `this`, and real privacy
Access modifiers: `public` (default), `protected` (this class + subclasses), `private` (this class only — and note different *instances* of the same class can read each other's privates). These are **compile-time only** (erased). For true runtime privacy use ECMAScript **`#fields`**. Enable `strictPropertyInitialization` so fields are initialized or nullable.

A **polymorphic `this` return type** makes builder/chainable APIs and subclassing work without overriding every method:

```ts
class Query { where(/*…*/): this { /*…*/; return this } }   // a subclass's where() returns the subclass
```

## `implements` an interface vs `extends` an abstract class
The core decision:
- An **interface** models a SHAPE, emits **no JS**, exists only at compile time — general and lightweight. Use `implements` for "this class conforms to T." A class can implement many interfaces. (Interfaces can declare instance properties + `readonly`, but not visibility modifiers or `static`.)
- An **abstract class** models only a CLASS, **emits real JS**, and can carry constructors, **default implementations**, and access modifiers — special-purpose and feature-rich. Extend one when several classes **share an implementation**.

Rule: **share behavior → abstract class; just need a shape contract → interface.**

`interface` vs `type` for the shape itself (same as ts-type-design): default to `interface`; `interface extends` catches incompatible overrides that `&` would silently allow; only `interface` supports declaration merging (use it in `.d.ts`). A class name is both a type (the instance shape) and a value (the constructor); use `typeof TheClass` to refer to the constructor. Keep hierarchies shallow — prefer composition over deep inheritance.

## Mixins, decorators, parameter properties
- **Mixins** simulate "can-do"/"has-a" composition: a mixin is a function that takes a class constructor and returns a class constructor (`type Ctor<T> = new (...args: any[]) => T` — the args must be `any[]` for the result to be extendable). Bound the input to require needed methods; apply many to compose behavior typesafely.
- **Decorators**: the books predate standardization (Cherny called them experimental, "avoid until mature"). As of **TypeScript 5.0 (2023) the standard, TC39 Stage-3 decorators are shipped and typed** (via contexts like `ClassMethodDecoratorContext`) — use them freely for their typed cases; reach for the older *legacy* form (the `experimentalDecorators` flag) only when a framework requires it (Angular, NestJS). One caveat still stands: a decorator that ADDS members isn't reflected in the class's type, so prefer a plain function (`withSerialize(MyClass)`) for shape-changing behavior.
- **Parameter properties** (`constructor(private name: string)`) — **prefer them**: they remove boilerplate while keeping the field fully typed and visibility-annotated, and they're idiomatic in DI-heavy code (NestJS/Angular). Just keep them explicitly typed. (Cherny uses them freely; Vanderkam, Item 72, argues for plain field declarations — a house-style call we resolve toward parameter properties.)

## Brands for nominal / opaque types
TS is structural, so `type UserId = string` and `type OrderId = string` are interchangeable — a real bug source. Brand them so only a deliberate constructor can produce a value:

```ts
type UserId = string & { readonly __brand: unique symbol };
const UserId = (s: string) => s as UserId;            // companion-object constructor
function lookup(id: UserId) { /*…*/ }
lookup(UserId('abc'));                                 // ✓
// lookup('abc')                                       // ✗ plain string rejected
```

`unique symbol` is one of TS's two truly nominal constructs (the other is `enum`, which you avoid — ts-type-design). At runtime the value is just a string; the brand is compile-time only (~one inlinable call of overhead). Overkill for small apps; a strong safety feature for large codebases with easily-confused IDs. Brands are also the type-safe version of unit suffixes (`Meters`, `Seconds`) instead of `timeMs`-style names.

## Anti-patterns to flag
- Using a **class** purely to namespace functions/data, with no instances/state/identity — plain data + functions are simpler.
- Assuming a class type **guarantees the constructor ran** — it doesn't, unless the class has `private`/`protected` fields.
- Using **`private`** when you need *runtime* privacy — that's `#fields`.
- Extending an **abstract class** just to share a shape (use an interface) — or implementing an interface when you actually need shared implementation (use an abstract class).
- **Decorators** for shape-changing behavior (TS won't see the added members) — use a function.
- Two distinct **ID/string types** modeled as bare `string` — brand them.
- Deep inheritance hierarchies where composition/mixins would be clearer.

**Source:** *Effective TypeScript* Items 13 (`type` vs `interface`), 64 (brands for nominal types), 72 (prefer ECMAScript: avoid decorators/parameter properties/`namespace`/`enum`). *Programming TypeScript* Ch 5 (classes, access modifiers, abstract classes, interfaces vs type aliases, `implements`, interface-vs-abstract-class decision, structural typing of classes + the private/protected nominal exception, polymorphic `this`, class generics, mixins, decorators caveat, `final` via private constructor, factory/builder patterns) and Ch 6 (type branding / simulating nominal types).
