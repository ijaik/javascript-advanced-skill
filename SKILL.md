---
name: javascript-advanced
description: "Guide writing, reviewing, debugging, and explaining advanced or subtle JavaScript behavior: this binding (call, apply, bind, new), closures and # private fields, property descriptors, Object.groupBy, Object.freeze/seal, prototypes, ES6 classes, Event Loop ordering, Promises, Fetch error handling, AbortController, Web Workers, Proxy/Reflect traps, Typed Arrays, ArrayBuffer, DataView, SharedArrayBuffer, and Atomics. Use for async race conditions, context/this bugs, object mutation constraints, metaprogramming, binary parsing, or shared-memory concurrency."
license: MIT
metadata:
  version: "1.0.0"
  author: "ijaik"
---

# JavaScript Advanced

Provide accurate, modern JavaScript guidance, code generation, debugging, and code review across five core advanced domains: functions and scope, objects and classes, asynchronous programming and concurrency, metaprogramming, and binary/shared-memory APIs.

## When to Use

Use this skill when the user asks to:

- Write, refactor, or explain advanced JavaScript functions, closures, IIFEs, callbacks, or `this` binding (`call`, `apply`, `bind`).
- Design or inspect JavaScript objects, property descriptors, accessors, prototypes, object protection (`seal`, `freeze`), or ES6 classes and inheritance.
- Build or debug asynchronous flows using the Event Loop, Promises, `async`/`await`, parallel combinators, `fetch()`, `AbortController`, or Web Workers.
- Intercept or customize runtime behavior using `Proxy` traps and `Reflect` forwarding.
- Work with binary buffers or multi-threaded shared memory via Typed Arrays, `ArrayBuffer`, `DataView`, `SharedArrayBuffer`, and `Atomics`.

## Reference Map

Load only the reference file(s) relevant to the current task to keep context focused:

| Domain                | Reference File                        | Topics Covered                                                                                                                                                                                                                                                 |
| --------------------- | ------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Functions and Scope   | `references/functions-and-scope.md`   | Definitions, hoisting, callbacks, `this` rules and precedence, `call`/`apply`/`bind`, IIFEs, closures, `#` private fields                                                                                                                                      |
| Objects and Classes   | `references/objects-and-classes.md`   | Creation, mutability, iteration, `Object.groupBy`, getters/setters, descriptors, protection, prototypes, classes, inheritance, static methods                                                                                                                  |
| Async and Concurrency | `references/async-and-concurrency.md` | Event Loop, task vs microtask queues, callbacks, Promises (sync executor, chaining), `async`/`await`, combinators (`AggregateError`), concurrency limiting, Fetch API (single-use body), debugging, `AbortController`, Web Workers, concurrency vs parallelism |
| Metaprogramming       | `references/metaprogramming.md`       | `Reflect` methods, `Proxy` patterns (logging, validation, virtual props), all 13 Proxy traps mapped to internal operations                                                                                                                                     |
| Binary and Atomics    | `references/binary-and-atomics.md`    | Typed Arrays, `ArrayBuffer`, `TextEncoder`/`TextDecoder`, `DataView` and endianness, `SharedArrayBuffer`, `Atomics`                                                                                                                                            |

## Steps

1. **Identify the domain and load the matching reference.** Match the user's problem to one or more rows in the Reference Map above and read the corresponding file before drafting code or explanations.
2. **Choose the right modern primitive.** Prefer modern standard features over legacy workarounds unless the user is maintaining older code:
   - Use ES modules, `let`, and `const` instead of IIFEs for routine scoping.
   - Use `#` private class fields instead of closure-based privacy inside classes.
   - Use `async`/`await` over nested callbacks or deeply chained `.then()` calls.
   - Use `globalThis` instead of environment-specific `window`, `global`, or `self`.
   - Use `Reflect` methods inside `Proxy` traps to preserve default internal object semantics.

3. **Apply the right concurrency model.** Separate I/O waiting from CPU computation so the main thread never freezes:
   - Use Promises and `async`/`await` for I/O waiting (network, timers, events).
   - Start independent async operations concurrently with `Promise.all()`, `Promise.allSettled()`, `Promise.any()`, or `Promise.race()` instead of sequential `await` calls.
   - Offload CPU-heavy loops or data processing to Web Workers because Promises and timers still run on the main thread.
   - Use `SharedArrayBuffer` with `Atomics` only when multiple threads need lock-free or synchronized shared-memory access.

4. **Verify correctness against concrete checks.** Before returning code or review feedback, confirm:
   - Every `fetch()` checks `response.ok` (and handles `204 No Content` before parsing JSON), with errors caught at the appropriate boundary using `try...catch` and cleanup in `finally`.
   - No `await` is placed inside `Array.prototype.forEach()` when sequential waiting is expected (use `for...of` instead).
   - Every `Proxy` trap returns the required type (for example, boolean for `set`, `deleteProperty`, `defineProperty`, `has`), respects target invariants, and forwards via `Reflect`.
   - Object mutation constraints match intent (`const` vs `preventExtensions` vs `seal` vs `freeze`) and account for strict mode throwing `TypeError` vs silent failure in sloppy mode.
   - Workers never touch `document`, `window`, or DOM APIs, and are terminated when finished.

## Quick Decision Tables

### `this` Binding Precedence (Highest to Lowest)

| Priority | Mechanism                                             | Resulting `this`                                                                                                                                                                                                                  |
| -------- | ----------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1        | `new` binding                                         | Newly created instance (overrides even `bind()`)                                                                                                                                                                                  |
| 2        | `bind()`                                              | Bound object (permanent except when called with `new`)                                                                                                                                                                            |
| 3        | `call()` / `apply()`                                  | Explicitly passed first argument                                                                                                                                                                                                  |
| 4        | Object method (`obj.fn()`)                            | The owning object (`obj`)                                                                                                                                                                                                         |
| 5        | Default binding (regular function) / global top level | Regular function: `globalThis` (non-strict) or `undefined` (strict, class bodies, ES modules). Top level: `globalThis` in classic scripts (strict or non-strict), `undefined` in ES modules, `module.exports` in Node.js CommonJS |

Note: Arrow functions do not bind their own `this`; they inherit `this` lexically from their enclosing scope.

### `call()` vs `apply()` vs `bind()`

| Method                  | Executes Immediately? | Arguments Format                               | Returns               |
| ----------------------- | --------------------- | ---------------------------------------------- | --------------------- |
| `fn.call(ctx, a, b)`    | Yes                   | Comma-separated list                           | Function return value |
| `fn.apply(ctx, [a, b])` | Yes                   | Array or array-like                            | Function return value |
| `fn.bind(ctx, a, b)`    | No                    | Comma-separated (supports partial application) | New bound function    |

### Object Protection Levels

| Method                       | Prevent Reassignment | Prevent Adding Props | Prevent Deleting / Reconfiguring | Prevent Value Changes                                              | Check With                                |
| ---------------------------- | -------------------- | -------------------- | -------------------------------- | ------------------------------------------------------------------ | ----------------------------------------- |
| `const`                      | Yes                  | No                   | No                               | No                                                                 | N/A                                       |
| `Object.preventExtensions()` | No                   | Yes                  | No                               | No                                                                 | `Object.isExtensible()` (returns `false`) |
| `Object.seal()`              | No                   | Yes                  | Yes                              | No                                                                 | `Object.isSealed()`                       |
| `Object.freeze()`            | No                   | Yes                  | Yes                              | Yes (shallow; internal slots like `Date`/`Map`/`Set` still mutate) | `Object.isFrozen()`                       |

### Promise Combinators

| Method                 | Waits For       | Rejects When                                 | Resolves To                                             |
| ---------------------- | --------------- | -------------------------------------------- | ------------------------------------------------------- |
| `Promise.all()`        | All fulfilled   | Any single promise rejects                   | Array of values                                         |
| `Promise.allSettled()` | All settled     | Never rejects due to input rejections        | Array of `{ status, value / reason }` objects           |
| `Promise.any()`        | First fulfilled | All input promises reject (`AggregateError`) | First fulfilled value                                   |
| `Promise.race()`       | First settled   | First settled promise rejects                | First fulfilled value (or rejects with first rejection) |

## Gotchas

- **Arrow functions as object methods:** Arrow functions do not bind `this` to the object. Use regular method shorthand for object methods, and use arrow functions inside methods only when you intentionally want to capture the outer `this`.
- **Passing invoked functions as callbacks:** Writing `setTimeout(fn(), 1000)` or `addEventListener("click", fn())` invokes `fn` immediately instead of passing a reference. Pass `fn` without parentheses.
- **Losing `this` in callbacks:** Passing `person.display` to `setTimeout` detaches `this`. Fix it with `person.display.bind(person)` or an arrow wrapper.
- **Forgetting `return` in `.then()`:** Failing to return a nested Promise inside `.then()` breaks chain ordering so the next `.then()` runs early.
- **Assuming `fetch()` rejects on HTTP 404/500:** `fetch()` only rejects on network failure or abort. Always check `if (!response.ok)` and throw an error explicitly.
- **Forgetting `await` on body parsing:** Both `fetch()` and `response.json()` / `response.text()` return Promises; forgetting the second `await` yields a pending Promise.
- **Using `await` inside `forEach()`:** `forEach()` does not await async callbacks. Use `for...of` for sequential work or `Promise.all(items.map(...))` for parallel work.
- **Assuming `Promise.all()` cancels remaining work:** Combinators only coordinate Promise results; underlying `fetch()` calls keep running after early rejection unless canceled with `AbortController`.
- **Reading a `Response` body twice:** Calling `response.json()` and then `response.text()` throws `TypeError`; call `response.clone()` before consuming either copy.
- **Expecting immediate screen repaints or `setTimeout(fn, 0)` execution:** Synchronous code runs to completion before the Event Loop drains microtasks (Promises/`await`). After microtasks drain, the browser _may_ render before the next task, depending on scheduling and display refresh.
- **Reusing an aborted `AbortController`:** Once aborted, create a new `AbortController` per request and handle cancellations (`controller.signal.aborted || err?.name === "AbortError"`) separately from unexpected errors.
- **Modifying built-in prototypes:** Never mutate `Object.prototype`, `Array.prototype`, or other standard prototypes; only modify your own constructors or use classes.
- **Calling `Atomics.wait()` on the main thread:** Browsers forbid blocking the main thread with `Atomics.wait()`. Only call `Atomics.wait()` inside Web Workers (or use `Atomics.waitAsync()` on the main thread), and in browsers ensure `globalThis.crossOriginIsolated` (COOP/COEP headers) is `true` for `SharedArrayBuffer`.
- **Proxying built-ins with internal slots:** Wrapping `Map`, `Set`, `Date`, `Promise`, or objects with `#` private fields in a `Proxy` throws `TypeError` if methods or getters (e.g., `Map.prototype.size`) run with `this === proxy`. Pass `target` as the receiver in `Reflect.get(target, prop, target)` and bind returned methods to `target` in the `get` trap.
- **`Object.defineProperty()` defaults:** New properties created with `Object.defineProperty()` default `writable`, `enumerable`, and `configurable` to `false` (opposite of object literal assignment).
- **`Object.groupBy()` null prototype:** `Object.groupBy()` returns a null-prototype object; use `Object.hasOwn(grouped, key)` instead of `grouped.hasOwnProperty(key)`.
- **`TypedArray.subarray()` vs `slice()`:** `subarray()` returns a zero-copy view sharing the same `ArrayBuffer`; `slice()` copies into a new buffer.
