---
name: ts-migration-and-interop
description: >-
  Consult when migrating a JavaScript codebase to TypeScript, mixing JS and TS, consuming an untyped or
  third-party JS library, or writing/shipping type declarations. Covers the incremental migration path
  (`allowJs` → `checkJs`/JSDoc → rename file-by-file up the dependency graph → enable `noImplicitAny`/
  `strict`), `.d.ts` and ambient declarations (`declare`), `@types`/DefinitelyTyped and where to put them,
  the type-lookup algorithm, augmenting modules/globals instead of monkey-patching, and preferring ES2015
  modules over `namespace`. Read this before renaming `.js` files, installing `@types/*`, writing a
  `declare module`, or extending a third-party library's types.
---

# TypeScript migration & JavaScript interop

Most real TS starts as an island in a JS sea. TS was designed for this; the path is incremental and you get safety/productivity wins at each step. Migration is a **pure refactor — it must not change runtime behavior.**

## The migration path at a glance
| Step | Setting / action | Effect |
|------|------------------|--------|
| 1 | `allowJs: true` | TS *transpiles* your JS (doesn't type-check it) — gets TS into the build/test chain |
| 2a | `checkJs: true` (or per-file `// @ts-check`) | TS infers + checks JS; silence noisy files with `// @ts-nocheck` |
| 2b | JSDoc (`@param`, `@returns`) | Type individual functions without converting the file |
| 3 | Rename `.js` → `.ts`, one at a time, **up the dependency graph** | Surfaces real errors; leaves first, tests last |
| 4 | Turn on `noImplicitAny`, then the rest of `strict`; finally `allowJs:false` | "Migration isn't done until `noImplicitAny` is on" |

## Migrate file-by-file, up the dependency graph
Typing a module surfaces errors in everything that imports it, so convert **leaves first** (they import nothing) and move toward the root; convert **tests last** (their passing unchanged is your safety net). Type your **third-party deps and external API responses first** — they're depended-on by everything and their types are hard to infer (source them from a schema — ts-runtime-boundary). Visualize the graph with a tool like `madge`.

Two strategies for the rename step: **"do it right"** (type shapes/fields/functions properly; toggle `noImplicitAny` on→off to find anys) or **"do it fast"** (mass-rename with `strict: false`, type hard cases as `any`, then flip strict flags one by one). A useful trick for the fast path: `type TODO_FROM_JS = any` so the temporary anys are greppable. During migration set `noImplicitAny: false` temporarily — but **`noImplicitAny` is the most important flag and migration isn't complete until it's on** (it flushes out declarations that are silently wrong, like a `number[]` that's really `number[][]`). Run tests and commit frequently; you can keep the tsconfig change uncommitted until the error count hits zero, and use project references (ts-project-config) to run different parts at different strictness.

When checking JS, note TS is LENIENT there: all params are optional, function/class property types are inferred from usage, and you may assign extra properties after declaring. Converting from JSDoc can silently LOSE safety (a param becomes implicit-any) — use the quick-fix to move JSDoc types into TS annotations, then delete them from the JSDoc.

## Type declarations (`.d.ts`) and ambient declarations
A `.d.ts` attaches types to untyped JS. It contains **only types** — no implementations, no default parameter values — and uses **`declare`** to assert "a value of this type exists in the JS somewhere." `tsc -d` generates `.d.ts` from your `.ts`; shipping compiled JS + `.d.ts` (rather than source) gives a smaller package, an unambiguous import, and faster consumer compiles (this is what makes project references work).

"Ambient" declarations live in a **script-mode** `.ts`/`.d.ts` (one with no `import`/`export`) and are available globally:
- **Ambient variable**: `declare const process: { env: { NODE_ENV: 'development' | 'production' } }` for a global the JS defines (a polyfill, `process.env`).
- **Ambient type**: `type UserId = string & {…}` in a script-mode file → usable everywhere without import.
- **Ambient module**: `declare module 'name' { export … }` (the name is the EXACT import path; a bare `declare module 'x'` stubs everything as `any`; wildcards like `declare module '*.css'` work if your build also handles them).

Top-level values need `declare`; top-level `type`/`interface` don't.

## `@types`, DefinitelyTyped, and the lookup algorithm
Three cases when you `npm install` a JS library: (1) it ships its own types → just use it; (2) types are on **DefinitelyTyped** → `npm install @types/x --save-dev`; (3) neither → options from cheapest to safest: `// @ts-ignore` the import (→ any), a stub `declare module 'x'` (any, but centralized in one file), a full ambient `declare module` declaration, then contribute it back (`dts-gen` scaffolds it).

Put `@types/*` in **`devDependencies`** — EXCEPT when your *own library's public API* exposes types from a package, in which case those `@types` must be a regular dependency so consumers get them. Beware the **"three versions" problem**: the library, its `@types`, and TS itself can drift out of sync; community types may be incomplete/stale.

How TS finds types (intuition): for a local JS import — a sibling `.d.ts`, else (with `allowJs`+`checkJs`) inferred from the JS, else `any`. For a third-party module — a local ambient declaration, else the package's `types`/`typings` field, else `node_modules/@types`, else the local algorithm. (`typeRoots` overrides the search folders; `types` whitelists which packages load.)

## Augment modules/globals — don't monkey-patch
To add to a library's or built-in's types, use **declaration merging** rather than reaching into prototypes blindly:

```ts
// add a method to a third-party module's type
declare module 'some-lib' {
  interface Options { retries?: number }
}
// add to a global built-in (module-mode file needs `declare global`)
declare global {
  interface Array<T> { last(): T | undefined }
}
```

Augmenting an interface must use the EXACT original signature. Prefer **composition / a wrapper** over extending a module when you can — extensions make modules brittle and load-order-dependent. (If you extend a built-in prototype, exclude the file from tsconfig so consumers must `import` it first, ensuring the runtime impl is installed.)

## Modules over namespaces; ES2015 modules
Use **ES2015 `import`/`export`** ("unless you're being chased by wolves"). Prefer **modules over `namespace`** for JS-standard alignment, explicit dependencies, module isolation (namespaces auto-merge; modules don't), and static analysis / dead-code elimination. `namespace` is a TS-only feature that compiles to global IIFE vars — avoid it (ts-runtime-boundary). Set `moduleResolution` to `"bundler"` (with a bundler) or `"nodenext"` (for Node) — the books' `"node"` is now the legacy `node10` mode. (Modernizing JS to ES modules + ES classes is itself the best *first* migration step — TS understands both with minimal annotation.)

## Anti-patterns to flag
- Converting a big JS file **all at once** mid-graph instead of leaves-first, tests-last.
- Leaving **`noImplicitAny` off** as the end state — migration isn't done until it's on.
- Refactoring logic **during** the rename step (migration must be a pure refactor) — note smells for later.
- A **hand-written** type for a library that has `@types` available — install the `@types` instead.
- Putting a library's **public-API** `@types` in `devDependencies` (consumers won't get them).
- **Monkey-patching** a prototype/library instead of declaration-merging its types (or, better, wrapping it).
- Using **`namespace`** for new code where ES modules belong.

**Source:** *Effective TypeScript* Items 79 (modern JS first), 80 (`@ts-check` + JSDoc), 81 (`allowJs`), 82 (convert up the graph), 83 (`noImplicitAny` to finish) — plus 65 (`@types` in devDependencies, with the public-API exception), 66 (the three-versions problem), 71 (augmentation), 76 (writing `.d.ts`). *Programming TypeScript* Ch 10 (ES2015 modules, modules over namespaces, declaration merging, `moduleResolution`), Ch 11 (`.d.ts`/ambient declarations, the 4-step migration, type-lookup algorithm, third-party JS, `@types`/DefinitelyTyped), Ch 12 (publishing, `types` field).
