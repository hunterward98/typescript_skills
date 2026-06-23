# TypeScript Skills — distilled from *Effective TypeScript* and *Programming TypeScript*.

A set of 12 flat, numbered skill files (`SKILL_1.md` … `SKILL_12.md`) for use in an AI coding workflow (Claude Code, Cursor, etc.). Each file is a self-contained skill with YAML frontmatter (`name` + `description`) so an agent knows *when* to consult it. This is slightly opinionated, since I use this for myself, so I encourage you to read over the skills and adapt them as you see fit.

These were rewritten **entirely from a full read of the two source books** — Dan Vanderkam's *Effective TypeScript* (2nd ed., 83 Items) and Boris Cherny's *Programming TypeScript* (O'Reilly 2019, 13 chapters). The guidance reflects what the books actually say; every code example is freshly written (no book code or prose is reproduced). Each skill ends with a `Source` line citing the specific Items/chapters it distills, so you can trace any rule back and refine it for your own use. I found this to be helpful, but you may wish to remove these for token optimzation, especially if you do not have the book on your desk.

## The unifying philosophy (both books agree)
**Make wrong code fail to compile. Prefer the safer-but-more-verbose option unless forced otherwise.** Let inference do the work in function bodies, but annotate the boundaries (signatures, return types, object literals, external data). Model your types so illegal states can't be represented. Push optionality and `null` to the edges. Validate anything that crosses the runtime boundary.

## Reading order / map
| File | Skill (`name`) | What it decides |
|------|----------------|-----------------|
| `SKILL_1.md`  | ts-type-system-model        | The mental model the rest assume: types as sets, structural typing, type vs value space, runtime erasure, variance, widening. **Start here.** |
| `SKILL_2.md`  | ts-project-config           | `tsconfig` and strictness: `strict: true`, which extra flags to add, `target`/`module`/`lib`, project references. |
| `SKILL_3.md`  | ts-type-design              | The central skill: only-valid-states, unions of interfaces, `interface` vs `type` vs `enum`, push null to the perimeter, precise > `string`, limit optionals, DRY types, imprecise > inaccurate. |
| `SKILL_4.md`  | ts-inference-and-annotations| Infer locals, annotate boundaries; control widening with `as const`/`satisfies`; contextual typing; build objects all-at-once. |
| `SKILL_5.md`  | ts-narrowing-and-guards     | Control-flow narrowing over `as`; discriminated unions + tags; user-defined guards & assertion functions; `never` exhaustiveness; alias consistency. |
| `SKILL_6.md`  | ts-any-unknown-assertions   | Contain the escape hatches: prefer `unknown` to `any`, annotations to assertions; `!` and definite-assignment; how to localize unsafety. |
| `SKILL_7.md`  | ts-functions                | Type whole function expressions; call signatures; default > optional params; type `this`; conditional/union return vs overloads; variadic tuples; options objects. |
| `SKILL_8.md`  | ts-generics-and-type-level  | Generics as constraints; the golden rule; bounded polymorphism; mapped/conditional/`infer`/template-literal types; distribution control; when to STOP; inference sites. |
| `SKILL_9.md`  | ts-classes-and-interfaces   | Plain data vs classes; classes are structural (private = nominal escape hatch); interface vs type vs abstract class; `implements`; polymorphic `this`; mixins; decorator caveat; brands. |
| `SKILL_10.md` | ts-async-and-errors         | async/await over callbacks; no floating promises; `catch` is `unknown`; the four error-handling strategies (null / throw / return-union / Option) and how to choose; typed event & worker protocols. |
| `SKILL_11.md` | ts-runtime-boundary         | A type is a claim, not a runtime guarantee: validate external data, generate types from schemas not samples, prefer ECMAScript features over TS-only ones. |
| `SKILL_12.md` | ts-migration-and-interop    | Incremental JS→TS migration; `allowJs`/`checkJs`/JSDoc; `.d.ts`/ambient declarations; `@types`/DefinitelyTyped; type lookup; augmentation; modules over namespaces. |

## Master decision quick-reference
- **Object shape** → `interface`. Need a union / tuple / mapped / conditional type → `type`. (S3, S9)
- **A fixed set of string values** → a union of string literals, **not an `enum`** (both books). (S3, S11)
- **A value that may be absent** → push the `null`/`undefined` to the perimeter; one check should unlock everything. (S3)
- **A return type that depends on the argument** → a conditional/union return; reach for overloads only when that can't express it (and keep the impl signature specific). (S7)
- **External data** (network, FS, user input, JSON) → validate it at the boundary with a schema that *derives* the type, so the check and the type can't drift. (S11)
- **An expected failure** → RETURN it (a typed error union, or Option) so the caller must handle it; **THROW** only for unexpected/programmer errors (TS has no checked exceptions). (S10)
- **An escape hatch needed** → prefer `unknown` + narrowing over `any`; prefer an annotation over an `as` assertion; localize it and comment why. (S6)
- **A generic type parameter** → only introduce it if it appears at least **twice** (the golden rule); otherwise it's a disguised assertion. (S8)

## Where these deliberately update the books
The skills were written from the books, then reconciled with current (early-2026) TypeScript practice. A handful of points were updated on purpose — each is noted inline in the relevant skill:
- **Decorators** (S9, S11): the books predate standardization; standard TC39 decorators shipped in TS 5.0 (2023), so they're treated as fine for their typed uses (legacy `experimentalDecorators` only when a framework needs it). The one remaining caveat: a *member-adding* decorator isn't reflected in the type.
- **`moduleResolution`** (S2, S12): `"bundler"` (with a bundler) or `"nodenext"` (Node), not the books' legacy `"node"`/`node10`.
- **Module tooling / publishing** (S2, S12): typescript-eslint (not TSLint), ESM-first publishing with a `package.json` `exports` map, `esModuleInterop`/`verbatimModuleSyntax` on — replacing the books' UMD/`es5` defaults.
- **Return depends on argument** (S7): conditional/union return types first (Vanderkam), with overloads reserved for genuinely distinct call forms (resolving the Cherny-vs-Vanderkam split).
- **Parameter properties** (S9): preferred when typed (resolving the same split toward the DI-idiomatic style).
- **Runtime validation** (S11): built around a schema library that derives the type (zod by default), including `.safeParse` → a typed result — a pattern Cherny (2019) predates.

Everything else reflects the books as written; each skill's `Source:` line cites the exact Items/chapters so you can trace any rule.

## How to use
Drop the folder into your agent's skills directory, or paste an individual `SKILL_N.md` into context when working on the relevant kind of problem. The `description` field is written to trigger the skill at the right moment.

*Attribution: distilled from *Effective TypeScript* (Vanderkam) and *Programming TypeScript* (Cherny). Buy the books; they're excellent and go far deeper than these summaries.*
