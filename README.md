# TypeScript Skills — distilled from *Effective TypeScript* and *Programming TypeScript*.

A set of 12 skills for use in an AI coding workflow (Claude Code, Cursor, etc.). Each skill lives in its own directory as a `SKILL.md` file — the layout agents discover automatically — with YAML frontmatter (`name` + `description`) so the agent knows *when* to consult it. This is slightly opinionated, since I use this for myself, so I encourage you to read over the skills and adapt them as you see fit.

### Two versions: `full/` and `lean/`
The skills ship in two parallel trees with identical names — pick one to drop into your agent's skills directory:
- **`full/`** — the complete skills, each ending with a `Source` line citing the specific Items/chapters it distills, so you can trace any rule back to the books and refine it for your own use.
- **`lean/`** — the same guidance with the `Source` citation notes stripped, for token efficiency. Reach for this when you want the rules in context without spending tokens on provenance (especially if you don't have the books on your desk).

Both are byte-for-byte identical apart from the trailing `Source` notes, so you can switch between them freely.

These were rewritten **entirely from a full read of the two source books** — Dan Vanderkam's *Effective TypeScript* (2nd ed., 83 Items) and Boris Cherny's *Programming TypeScript* (O'Reilly 2019, 13 chapters). The guidance reflects what the books actually say; every code example is freshly written (no book code or prose is reproduced).

## The unifying philosophy (both books agree)
**Make wrong code fail to compile. Prefer the safer-but-more-verbose option unless forced otherwise.** Let inference do the work in function bodies, but annotate the boundaries (signatures, return types, object literals, external data). Model your types so illegal states can't be represented. Push optionality and `null` to the edges. Validate anything that crosses the runtime boundary.

## Reading order / map
Each skill is named by what it decides; an agent selects one by matching its `description` frontmatter to the task. The same names appear under both `full/` and `lean/`. Read `ts-type-system-model` first — the rest assume it.

| Skill (directory) | What it decides |
|-------------------|-----------------|
| `ts-type-system-model`         | The mental model the rest assume: types as sets, structural typing, type vs value space, runtime erasure, variance, widening. **Start here.** |
| `ts-project-config`            | `tsconfig` and strictness: `strict: true`, which extra flags to add, `target`/`module`/`lib`, project references. |
| `ts-type-design`               | The central skill: only-valid-states, unions of interfaces, `interface` vs `type` vs `enum`, push null to the perimeter, precise > `string`, limit optionals, DRY types, imprecise > inaccurate. |
| `ts-inference-and-annotations` | Infer locals, annotate boundaries; control widening with `as const`/`satisfies`; contextual typing; build objects all-at-once. |
| `ts-narrowing-and-guards`      | Control-flow narrowing over `as`; discriminated unions + tags; user-defined guards & assertion functions; `never` exhaustiveness; alias consistency. |
| `ts-any-unknown-assertions`    | Contain the escape hatches: prefer `unknown` to `any`, annotations to assertions; `!` and definite-assignment; how to localize unsafety. |
| `ts-functions`                 | Type whole function expressions; call signatures; default > optional params; type `this`; conditional/union return vs overloads; variadic tuples; options objects. |
| `ts-generics-and-type-level`   | Generics as constraints; the golden rule; bounded polymorphism; mapped/conditional/`infer`/template-literal types; distribution control; when to STOP; inference sites. |
| `ts-classes-and-interfaces`    | Plain data vs classes; classes are structural (private = nominal escape hatch); interface vs type vs abstract class; `implements`; polymorphic `this`; mixins; decorator caveat; brands. |
| `ts-async-and-errors`          | async/await over callbacks; no floating promises; `catch` is `unknown`; the four error-handling strategies (null / throw / return-union / Option) and how to choose; typed event & worker protocols. |
| `ts-runtime-boundary`          | A type is a claim, not a runtime guarantee: validate external data, generate types from schemas not samples, prefer ECMAScript features over TS-only ones. |
| `ts-migration-and-interop`     | Incremental JS→TS migration; `allowJs`/`checkJs`/JSDoc; `.d.ts`/ambient declarations; `@types`/DefinitelyTyped; type lookup; augmentation; modules over namespaces. |

## Master decision quick-reference
- **Object shape** → `interface`. Need a union / tuple / mapped / conditional type → `type`. (`ts-type-design`, `ts-classes-and-interfaces`)
- **A fixed set of string values** → a union of string literals, **not an `enum`** (both books). (`ts-type-design`, `ts-runtime-boundary`)
- **A value that may be absent** → push the `null`/`undefined` to the perimeter; one check should unlock everything. (`ts-type-design`)
- **A return type that depends on the argument** → a conditional/union return; reach for overloads only when that can't express it (and keep the impl signature specific). (`ts-functions`)
- **External data** (network, FS, user input, JSON) → validate it at the boundary with a schema that *derives* the type, so the check and the type can't drift. (`ts-runtime-boundary`)
- **An expected failure** → RETURN it (a typed error union, or Option) so the caller must handle it; **THROW** only for unexpected/programmer errors (TS has no checked exceptions). (`ts-async-and-errors`)
- **An escape hatch needed** → prefer `unknown` + narrowing over `any`; prefer an annotation over an `as` assertion; localize it and comment why. (`ts-any-unknown-assertions`)
- **A generic type parameter** → only introduce it if it appears at least **twice** (the golden rule); otherwise it's a disguised assertion. (`ts-generics-and-type-level`)

## Where these deliberately update the books
The skills were written from the books, then reconciled with current (early-2026) TypeScript practice. A handful of points were updated on purpose — each is noted inline in the relevant skill:
- **Decorators** (`ts-classes-and-interfaces`, `ts-runtime-boundary`): the books predate standardization; standard TC39 decorators shipped in TS 5.0 (2023), so they're treated as fine for their typed uses (legacy `experimentalDecorators` only when a framework needs it). The one remaining caveat: a *member-adding* decorator isn't reflected in the type.
- **`moduleResolution`** (`ts-project-config`, `ts-migration-and-interop`): `"bundler"` (with a bundler) or `"nodenext"` (Node), not the books' legacy `"node"`/`node10`.
- **Module tooling / publishing** (`ts-project-config`, `ts-migration-and-interop`): typescript-eslint (not TSLint), ESM-first publishing with a `package.json` `exports` map, `esModuleInterop`/`verbatimModuleSyntax` on — replacing the books' UMD/`es5` defaults.
- **Return depends on argument** (`ts-functions`): conditional/union return types first (Vanderkam), with overloads reserved for genuinely distinct call forms (resolving the Cherny-vs-Vanderkam split).
- **Parameter properties** (`ts-classes-and-interfaces`): preferred when typed (resolving the same split toward the DI-idiomatic style).
- **Runtime validation** (`ts-runtime-boundary`): built around a schema library that derives the type (zod by default), including `.safeParse` → a typed result — a pattern Cherny (2019) predates.

Everything else reflects the books as written; each skill's `Source:` line (in the `full/` tree) cites the exact Items/chapters so you can trace any rule.

## How to use
Pick one tree — `full/` (with `Source` citations) or `lean/` (citations stripped, for token efficiency) — and drop its skill directories into your agent's skills directory (e.g. `.claude/skills/`). The agent will surface each one when its `description` matches the task at hand. You can also paste an individual `<version>/<skill-name>/SKILL.md` into context when working on the relevant kind of problem.

*Attribution: distilled from *Effective TypeScript* (Vanderkam) and *Programming TypeScript* (Cherny). Buy the books; they're excellent and go far deeper than these summaries.*
