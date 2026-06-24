---
name: ts-async-and-errors
description: >-
  Consult when writing asynchronous code or designing how a function reports failure. Covers preferring
  async/await over callbacks and raw promises, not mixing sync and async, why a `catch` binding is
  `unknown`, and — the core decision — the four error-handling strategies (return null, throw, return a
  typed error union, or an Option/Result type) with the explicit tradeoffs that pick between them.
  Also covers typing event emitters and worker/cross-thread message protocols with mapped types. Read
  this before deciding whether a function should throw or return its error, before writing a `.then`
  chain, or before typing `postMessage`/event-emitter channels.
---

# TypeScript async & error handling

## Async: prefer async/await, and never mix sync with async
| Rule | Why |
|------|-----|
| `async`/`await` over raw promises over callbacks | Linear, composable, and `try/catch` works for async; callbacks → "pyramid of doom" with no type-level signal that a function is even async |
| A function is **always sync or always async**, never both | The "half-synchronous" cache-callback bug is easy to write and hard to find |
| Don't leave a promise **floating** | An unhandled rejection is an untyped error you'll never see at compile time |
| Treat a `catch`/rejection value as **`unknown`** | JS can `throw` anything — not just `Error` |

Callbacks give no hint in their type that they're asynchronous (the signature looks identical to a sync one) and sequence poorly. Promises flatten that; `await` is sugar for `.then` (use it in an `async` function, with normal `try/catch`/`finally` instead of `.catch`). An `async` function ALWAYS returns a promise even with no `await`, and returning a promise from one does NOT double-wrap (`Promise<T>`, not `Promise<Promise<T>>`).

⚠️ **Promise rejections are untyped** — TS can't encode "which errors a function may throw" in its signature (no checked exceptions). A `catch (e)` binding is `unknown`; narrow it before use:

```ts
try { await risky(); }
catch (e) {
  if (e instanceof MyError) handle(e);   // narrow first
  else throw e;                          // rethrow what you don't recognize
}
```

## The four error-handling strategies (the core decision)
Both books treat this as a deliberate choice. Pick by three questions: do you need to explain *why* it failed, force the caller to *handle* it, and *compose* failing steps?

| Strategy | Detail on failure? | Forces handling? | Composes? | Use when |
|----------|:---:|:---:|:---:|----------|
| **Return `null`** (`T \| null`) | ✗ | ✓ (checker) | poorly | The lightest case — one operation, reason doesn't matter |
| **Throw an exception** | ✓ (custom `Error` subclass) | ✗ (no checked exceptions) | ✓ (one try/catch) | Genuinely *exceptional* / programmer errors |
| **Return a typed error union** (`T \| E1 \| E2`) | ✓ | ✓ (checker) | verbose | *Expected* failures the caller must handle |
| **Option / Result type** | ✗ (None) | ✓ | ✓ (`flatMap`/`getOrElse`) | A *chain* of fallible steps |

**Return `null`** — `function parse(s): Date | null` forces the caller to check, but loses the reason (bad for logs and user feedback) and composes poorly (a null check after every step).

**Throw** — a custom `class InvalidDateError extends RangeError {}` carries detail and lets you wrap many steps in one `try/catch`; **always rethrow** what you don't recognize. The catch: TS has no `throws` clause, so nothing tells the caller to handle it — a lazy caller simply won't. Best reserved for the unexpected.

**Return a typed error union** — "TS isn't Java," but a union return achieves the same as checked exceptions: the caller is FORCED at compile time to handle each case (or rethrow). This is the **Result/Either** idea and matches the cross-book rule: **RETURN expected errors, THROW for bugs.**

```ts
class NotFound { readonly type = 'not_found' as const }
class Forbidden { readonly type = 'forbidden' as const }

function getUser(id: string): User | NotFound | Forbidden { /*…*/ }

const r = getUser(id);
if (r instanceof NotFound) {/*…*/}
else if (r instanceof Forbidden) {/*…*/}
else { /* r is User */ }
```

Its downside: the error union grows as it propagates up the call stack (`T | E1` → `… | E2` → `… | E3`) — verbose, but excellent safety.

**Option / Result type** (`Some`/`None`, from Haskell/OCaml/Scala/Rust) — a container with `flatMap`/`getOrElse` that lets you chain fallible steps cleanly; shines for sequences where each step may fail. Not built into JS (use a library or write one). Like `null`, a `None` says "failed" without why, and it doesn't interoperate with non-Option code (you must wrap those APIs).

## Type your event and message protocols
Even an unsafe underlying API (an event emitter, `postMessage`, a worker) can be **wrapped in a typesafe API**. The pattern: a SHAPE mapping each channel to its payload, then map over it.

```ts
type Events = {
  ready: void;
  error: Error;
  message: { from: string; text: string };
};

interface Emitter {
  on<E extends keyof Events>(event: E, handler: (payload: Events[E]) => void): void;
  emit<E extends keyof Events>(event: E, payload: Events[E]): void;
}
```

Now you can't misspell a channel, mistype a payload, or forget one — and it self-documents via autocomplete. This is exactly how the standard library types DOM events (`addEventListener<K extends keyof WindowEventMap>`). The same shape types **cross-thread protocols**: model `Commands` (main→worker) and `Events` (worker→main) as maps of argument tuples; for request/response, a `Protocol` of `{ in; out }` per command yields a typed `(...args: P[K]['in']) => Promise<P[K]['out']>`. For real systems, reach for a schema-driven tool (gRPC/GraphQL/Swagger) — see ts-runtime-boundary.

## Anti-patterns to flag
- **Callbacks** (or raw `.then` chains) where async/await would be clearer; a **floating** promise with no error handling.
- A function that's **sometimes sync, sometimes async** (the half-synchronous bug).
- Treating a `catch` value as an `Error` **without narrowing** (it's `unknown`; JS can throw anything) — or swallowing unrecognized errors instead of rethrowing.
- **Throwing** an *expected* failure the caller must handle (there's no checked-exception signal) — return a typed error instead.
- **Returning `null`** for a failure whose *reason* the caller needs — use a typed error union or Option.
- A stringly-typed, **untyped event emitter / `postMessage`** where a mapped-type protocol would prevent channel/payload mistakes.

**Source:** *Effective TypeScript* Item 27 (async over callbacks; always-async; rejections untyped) — plus the throw-for-bugs / return-for-expected-errors guidance. *Programming TypeScript* Ch 7 (the four strategies — return null, throw, return exceptions/union, Option — with their tradeoffs) and Ch 8 (event loop, callbacks, promises, async/await, `catch` is `unknown`, typed event emitters, typesafe worker/cross-thread message protocols).
