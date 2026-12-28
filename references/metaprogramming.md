# JavaScript Metaprogramming: Proxy and Reflect

Reference guide for runtime inspection, interception, `Reflect` operations, and all 13 ECMAScript `Proxy` traps.

## 1. Metaprogramming Overview

Metaprogramming allows code to inspect, intercept, modify, or dynamically generate code and object behavior at runtime. Common applications include:

- Property validation and access control.
- Logging, profiling, and debugging property reads/writes.
- Virtual or computed properties.
- Reactive state tracking (used by frameworks like Vue, MobX, and Svelte).
- ORM/database mapping and dynamic APIs.

Simple metaprogramming starts with `Object.keys()`, `Object.defineProperty()`, and `new Function(...)`, while full interception relies on `Proxy` paired with `Reflect`.

## 2. The `Reflect` Object (ES6)

`Reflect` provides clean, function-based methods mirroring every low-level internal JavaScript object operation. It was introduced alongside `Proxy` so traps can safely forward intercepted operations with predictable return values (such as booleans instead of thrown errors or operators like `in`/`delete`).

### When to Use `Reflect`

- Inside `Proxy` trap handlers for safe forwarding that matches native object semantics (especially passing `receiver` for getters/setters).
- When you need functional equivalents of operators (`in`, `delete`, `new`) or consistent boolean success return values.
- For ordinary object manipulation outside metaprogramming, stick to normal JavaScript syntax.

### `Reflect` Methods Reference

| Method                                        | Equivalent Operation                            | Returns                      | Notes                                                                                                                                               |
| --------------------------------------------- | ----------------------------------------------- | ---------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| `Reflect.get(obj, prop, receiver?)`           | `obj[prop]`                                     | Property value               | Preserves `this` (`receiver`) for getters                                                                                                           |
| `Reflect.set(obj, prop, val, receiver?)`      | `obj[prop] = val`                               | Boolean                      | Preserves `this` (`receiver`) for setters                                                                                                           |
| `Reflect.has(obj, prop)`                      | `prop in obj`                                   | Boolean                      | Functional `in` operator                                                                                                                            |
| `Reflect.deleteProperty(obj, prop)`           | `delete obj[prop]`                              | Boolean                      | Functional `delete` operator                                                                                                                        |
| `Reflect.apply(fn, thisArg, args)`            | `fn.apply(thisArg, args)`                       | Function result              | Cleaner for meta-calls and Proxy `apply` trap                                                                                                       |
| `Reflect.construct(Ctor, args, newTarget?)`   | `new Ctor(...args)`                             | New instance                 | Supports custom `new.target` subclassing                                                                                                            |
| `Reflect.defineProperty(obj, prop, desc)`     | `Object.defineProperty(...)`                    | Boolean                      | Returns boolean for definition success/failure (still throws `TypeError` if `obj` is not an object)                                                 |
| `Reflect.getOwnPropertyDescriptor(obj, prop)` | `Object.getOwnPropertyDescriptor(...)`          | Descriptor or `undefined`    | Throws `TypeError` if `obj` is non-object                                                                                                           |
| `Reflect.ownKeys(obj)`                        | `getOwnPropertyNames` + `getOwnPropertySymbols` | Array of strings and symbols | Unlike `Object.keys()`, includes non-enumerable and symbol keys                                                                                     |
| `Reflect.isExtensible(obj)`                   | `Object.isExtensible(obj)`                      | Boolean                      | Throws `TypeError` on primitives (unlike `Object.isExtensible(1) === false`)                                                                        |
| `Reflect.preventExtensions(obj)`              | `Object.preventExtensions(obj)`                 | Boolean                      | Returns success boolean                                                                                                                             |
| `Reflect.getPrototypeOf(obj)`                 | `Object.getPrototypeOf(obj)`                    | Object or `null`             | Throws `TypeError` on non-objects                                                                                                                   |
| `Reflect.setPrototypeOf(obj, proto)`          | `Object.setPrototypeOf(obj, proto)`             | Boolean                      | Returns success boolean instead of throwing on failure (still throws `TypeError` if `obj` is non-object or `proto` is neither an object nor `null`) |

## 3. `Proxy` and the Proxy + Reflect Flow

A `Proxy` wraps a `target` object or function with a `handler` object containing trap functions:

```js
const proxy = new Proxy(target, handler);
```

Standard flow: Caller interacts with `proxy` -> `Proxy` trap intercepts -> custom logic runs (log, validate, transform) -> `Reflect` forwards to `target` -> `target` executes the real operation.

### Pattern: Logging with Safe Forwarding

```js
const user = { name: "Jan", age: 40 };

const loggedUser = new Proxy(user, {
  get(target, property, receiver) {
    console.log("Getting:", property);
    return Reflect.get(target, property, receiver);
  },
  set(target, property, value, receiver) {
    console.log("Setting:", property, "=", value);
    return Reflect.set(target, property, value, receiver);
  },
});
```

### Pattern: Validation

```js
const validatedUser = new Proxy(user, {
  set(target, prop, value, receiver) {
    if (prop === "age" && (!Number.isFinite(value) || value < 0)) {
      throw new RangeError("Age must be a finite non-negative number");
    }
    return Reflect.set(target, prop, value, receiver);
  },
});
```

### Pattern: Virtual Properties

```js
const person = { first: "John", last: "Doe" };

const virtualPerson = new Proxy(person, {
  get(target, prop, receiver) {
    if (prop === "fullName") {
      return `${target.first} ${target.last}`;
    }
    return Reflect.get(target, prop, receiver);
  },
});
```

## 4. All 13 ECMAScript Proxy Traps

Every Proxy trap maps 1-to-1 to an internal engine operation and its corresponding `Reflect` method:

| Trap Name                                | Internal Operation      | Triggered By                                                                                         | Required Return Value                                                                                                                               | Forwarding Call                                  |
| ---------------------------------------- | ----------------------- | ---------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------ |
| `get(target, prop, receiver)`            | `[[Get]]`               | `proxy.p`, `proxy["p"]`                                                                              | Property value                                                                                                                                      | `Reflect.get(target, prop, receiver)`            |
| `set(target, prop, value, receiver)`     | `[[Set]]`               | `proxy.p = v`                                                                                        | Boolean (`true` = success, `false` throws in strict mode)                                                                                           | `Reflect.set(target, prop, value, receiver)`     |
| `has(target, prop)`                      | `[[HasProperty]]`       | `"p" in proxy`                                                                                       | Boolean                                                                                                                                             | `Reflect.has(target, prop)`                      |
| `deleteProperty(target, prop)`           | `[[Delete]]`            | `delete proxy.p`                                                                                     | Boolean                                                                                                                                             | `Reflect.deleteProperty(target, prop)`           |
| `apply(target, thisArg, args)`           | `[[Call]]`              | `proxy()`, `proxy.call()`, `proxy.apply()`                                                           | Call return value                                                                                                                                   | `Reflect.apply(target, thisArg, args)`           |
| `construct(target, args, newTarget)`     | `[[Construct]]`         | `new proxy()` (only with `new`)                                                                      | Object (new instance)                                                                                                                               | `Reflect.construct(target, args, newTarget)`     |
| `getOwnPropertyDescriptor(target, prop)` | `[[GetOwnProperty]]`    | `Object.getOwnPropertyDescriptor()`                                                                  | Descriptor object or `undefined`                                                                                                                    | `Reflect.getOwnPropertyDescriptor(target, prop)` |
| `defineProperty(target, prop, desc)`     | `[[DefineProperty]]`    | `Object.defineProperty()`                                                                            | Boolean                                                                                                                                             | `Reflect.defineProperty(target, prop, desc)`     |
| `getPrototypeOf(target)`                 | `[[GetPrototypeOf]]`    | `Object.getPrototypeOf()`                                                                            | Object or `null`                                                                                                                                    | `Reflect.getPrototypeOf(target)`                 |
| `setPrototypeOf(target, proto)`          | `[[SetPrototypeOf]]`    | `Object.setPrototypeOf()`                                                                            | Boolean                                                                                                                                             | `Reflect.setPrototypeOf(target, proto)`          |
| `isExtensible(target)`                   | `[[IsExtensible]]`      | `Object.isExtensible()`                                                                              | Boolean (must match target)                                                                                                                         | `Reflect.isExtensible(target)`                   |
| `preventExtensions(target)`              | `[[PreventExtensions]]` | `Object.preventExtensions()`                                                                         | Boolean                                                                                                                                             | `Reflect.preventExtensions(target)`              |
| `ownKeys(target)`                        | `[[OwnPropertyKeys]]`   | `Object.keys()`, `getOwnPropertyNames()`, `getOwnPropertySymbols()`, `Reflect.ownKeys()`, `for...in` | Array-like object of unique string/symbol keys (must include all non-configurable own keys, and match exact own keys if `target` is non-extensible) | `Reflect.ownKeys(target)`                        |

### Proxy Pitfalls and Helpers

- **Internal slots (`Map`, `Set`, `Date`, `Promise`, `#` private fields):** Methods and getters (e.g., `Map.prototype.size`) on built-ins with internal slots fail with `TypeError` when called with `this === proxy`. In a `get` trap wrapping such targets, pass `target` as receiver to `Reflect.get(target, prop, target)` and bind returned functions to `target` (`typeof val === "function" ? val.bind(target) : val`) — limit this to built-ins with internal slots, because using `target` and `.bind(target)` bypasses the `Proxy` for `this` inside ordinary object getters/methods.
- **Trap invariants:** The engine enforces invariants on all 13 traps (`get`, `set`, `has`, `deleteProperty`, `apply`, `construct`, `getOwnPropertyDescriptor`, `defineProperty`, `getPrototypeOf`, `setPrototypeOf`, `isExtensible`, `preventExtensions`, and `ownKeys`). For example, a trap cannot report a non-configurable, non-writable property as a different value, return `true` from `preventExtensions` while `target` is still extensible, change the prototype of a non-extensible target, or omit non-configurable keys (or add/remove keys on a non-extensible target) in `ownKeys`.
- **`Proxy.revocable(target, handler)`:** Returns `{ proxy, revoke }` when you need to permanently disable access to a proxied object later.
- **Forwarding `receiver`:** Always pass `receiver` into `Reflect.get` and `Reflect.set` so getters and setters on the target or its prototype chain bind `this` properly through the Proxy.
