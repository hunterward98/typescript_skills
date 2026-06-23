---
name: ts-project-config
description: >-
  Consult when setting up or auditing a tsconfig.json, deciding strictness, choosing target/module/lib,
  diagnosing "this errors on my machine but not my coworker's", or speeding up compilation on a large
  project. Covers why `strict: true` is the single most important setting, which extra safety flags are
  worth adding, what target/module/lib actually control, and project references. Read this before
  writing any new TS project or when type errors seem to appear/disappear inconsistently across machines.
---

# TypeScript project configuration & strictness

Behavior depends entirely on compiler options (there are 100+). Put them in a `tsconfig.json` (run `tsc --init`) so coworkers and tooling agree — never rely on CLI flags alone. If you can't reproduce a coworker's error, **check your options match first.**

## Defaults at a glance
| Setting | Default for new code | Why |
|---------|----------------------|-----|
| `strict` | **`true`** | The single most important knob; turns on the whole family of semantic checks. Both books: every project. |
| `noImplicitAny` | on (in `strict`) | The most important individual flag — without it, untyped values silently become `any` and hide real bugs |
| `strictNullChecks` | on (in `strict`) | Makes `null`/`undefined` their own types so the checker catches null-pointer bugs |
| `noUncheckedIndexedAccess` | **add it** | Array/object index access becomes `T | undefined` — catches out-of-bounds reads (not in `strict`) |
| `target` | `es2015`+ (or `es5` if unsure) | The JS version to emit |
| `module` | depends on environment | `commonjs` for Node; bundler-specific for browser |
| `lib` | match your runtime | Which APIs to ASSUME exist (does not implement them) |

## `strict: true` is the foundation
`strict` enables `noImplicitAny`, `strictNullChecks`, `strictFunctionTypes`, `strictBindCallApply`, `strictPropertyInitialization`, `noImplicitThis`, `alwaysStrict`, and more. Cherny's stance: turn it on for **every** project and aim for ~100% type coverage; the only time to relax it is mid-migration (see ts-migration-and-interop). Vanderkam's framing: TS without `noImplicitAny` "feels like a different language," and a project gets most of TS's benefit from `noImplicitAny` alone even before `strictNullChecks`.

Order when migrating: enable `noImplicitAny` first, then `strictNullChecks`, then the rest.

## The individual safety flags (all bundled in `strict` unless noted)
- `noImplicitAny` — error when a type would silently be inferred as `any`. **The** flag.
- `strictNullChecks` — `null`/`undefined` are no longer members of every type; `const x: number = null` errors. Fix by widening to a union, narrowing with a guard, or (last resort) `!`.
- `strictFunctionTypes` — function parameters are checked **contravariantly** (safe). The legacy default is unsafely covariant (see ts-type-system-model on variance).
- `strictPropertyInitialization` — class fields must be initialized or nullable.
- `noImplicitThis` — error on an untyped `this` (doesn't cover classes/object methods).
- `strictBindCallApply` — type-safe `bind`/`call`/`apply`.
- `alwaysStrict` — emit `"use strict"`.

**Worth adding beyond `strict`:**
- `noUncheckedIndexedAccess` — makes `arr[i]` and `obj[key]` yield `T | undefined`. Catches a whole class of bugs, but is "not a free lunch": it also flags accesses you know are valid, so you'll add guards/`!` in places. Turn it on deliberately.
- `noImplicitReturns` — every code path must return (pairs with exhaustiveness checking, ts-narrowing-and-guards).
- `noFallthroughCasesInSwitch` — each `case` must `break` or `return`.
- `noUnusedLocals` / `noUnusedParameters` — warn on dead bindings (prefix a param with `_` to opt out).
- `exactOptionalPropertyTypes` — distinguishes "missing" from "present and `undefined`."
- `verbatimModuleSyntax` / `isolatedModules` — make import elision explicit (`import type`), important for bundlers (see ts-runtime-boundary/ts-migration-and-interop).

## target / module / lib (what each one actually does)
These three are independent and easy to confuse:
- **`target`** — the JS *version* `tsc` emits. `tsc` transpiles most modern *syntax* (let/const, classes, `async`/`await`, `for-of`, spread) down to older versions. `es5` is a safe default if unsure.
- **`module`** — the module *system* to emit. Modern defaults: `nodenext` for Node (honors `package.json` `exports` and the ESM/CJS split), `esnext`/`preserve` when a bundler (Vite/webpack/esbuild) does the final emit, `commonjs` only for a legacy Node target. (`amd`/`systemjs`/`umd` are legacy.)
- **`moduleResolution`** — set it to match `module`: **`bundler`** when a bundler resolves imports, **`nodenext`** for Node. The old `node` mode (now `node10`) and especially `classic` are legacy — don't reach for them in a new project. (`module: "nodenext"` implies `moduleResolution: "nodenext"`.)
- **`lib`** — which library *features* `tsc` may ASSUME are available (e.g. `es2015`, `dom`, `webworker`). **It only includes type declarations; it emits nothing and does NOT make the feature exist at runtime.** Add `"dom"` for browser code, `"webworker"` for worker code.

⚠️ **`tsc` transpiles syntax but does NOT polyfill library features.** If you target an old runtime, `Promise`/`Map`/`Set`/`Array.prototype.includes` etc. must be polyfilled separately (core-js, Polyfill.io) — then list them in `lib` so the checker knows they're available. It is on YOU to ensure `lib` matches what the runtime actually provides (the `dom` lib won't make the DOM work in Node).

## Large projects: project references & speed
For a few hundred files or more, compilation gets slow. Use **project references**: split into sub-projects, each with its own `tsconfig.json` containing `composite: true`, `declaration: true`, `declarationMap: true`, and a `references` array. Sub-projects see each other's emitted `.d.ts` + JS but NOT each other's source, so editing one project doesn't force re-type-checking the others. Build with `tsc -b`. Share a base config across sub-projects via `extends`. (Different sub-projects can even run at different strictness levels — handy during migration.)

Other build settings: emit source maps (`sourceMap`) in dev and ship them to prod (except don't ship to the browser if you rely on obscurity). For shipping a library to npm today, publish **ESM-first**: `declaration: true`, `module: "nodenext"`, a modern `target` (e.g. `es2022`), and a `package.json` `exports` map (`"types"`, `"import"`, and a `"require"` entry only if you need dual CJS/ESM); keep `esModuleInterop: true` and `verbatimModuleSyntax: true`. `.npmignore` your `*.ts` but keep `*.d.ts`. (The books' `module: "umd"` / `target: "es5"` advice is dated — UMD is legacy.)

## Anti-patterns to flag
- A new project **without `strict: true`**. Turn it on from day one.
- Leaving `noImplicitAny` off as a permanent state (it's a *migration* setting — see ts-migration-and-interop).
- Assuming `lib`/`target` polyfill missing **library** features. They don't; `tsc` only transpiles syntax.
- `moduleResolution: "classic"` or the legacy `"node"`/`"node10"` in a new project — use `"bundler"` or `"nodenext"` to match modern resolution (`exports` maps, ESM).
- Hand-tuning CLI flags instead of committing a `tsconfig.json` the whole team shares.

**Source:** *Effective TypeScript* Item 2 (compiler options, `strict`, `noImplicitAny`, `strictNullChecks`, `noUncheckedIndexedAccess`) + Item 78 (project references). *Programming TypeScript* Ch 2 (`strict: true`, lib/module/target), Ch 12 (transpile-vs-polyfill, source maps, project references, publishing), Appendix F (the full safety-flag list).
