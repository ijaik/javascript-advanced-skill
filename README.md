# JavaScript Advanced Skill

An [Agent Skill](https://agentskills.io) that gives AI coding agents accurate, compact reference material for advanced and subtle JavaScript behavior across five core domains.

## Domains Covered

| Domain                | Reference File                        | Topics                                                                                                                                                                                                                                                         |
| --------------------- | ------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Functions and Scope   | `references/functions-and-scope.md`   | Definitions, hoisting, callbacks, `this` rules and precedence (incl. `new`), `call`/`apply`/`bind`, IIFEs, closures, `#` private fields                                                                                                                        |
| Objects and Classes   | `references/objects-and-classes.md`   | Creation, mutability, iteration, `Object.groupBy`, accessors, property descriptors, `preventExtensions`/`seal`/`freeze`, prototypes, ES6 classes                                                                                                               |
| Async and Concurrency | `references/async-and-concurrency.md` | Event Loop, task vs microtask queues, Promises (sync executor, chaining), `async`/`await`, combinators (`AggregateError`), concurrency limiting, Fetch error handling (single-use body), debugging, `AbortController`, Web Workers, concurrency vs parallelism |
| Metaprogramming       | `references/metaprogramming.md`       | `Reflect` API, `Proxy` patterns and pitfalls (internal slots, invariants, `Proxy.revocable`), all 13 Proxy traps                                                                                                                                               |
| Binary and Atomics    | `references/binary-and-atomics.md`    | Typed Arrays, `ArrayBuffer`, `TextEncoder`/`TextDecoder`, `DataView` and endianness, `SharedArrayBuffer`, `Atomics` (`wait`/`waitAsync`/`notify`)                                                                                                              |

## Install

### Via `skills.sh` / `npx skills`

```bash
# Install into the current project
npx skills add ijaik/javascript-advanced-skill

# Install globally
npx skills add ijaik/javascript-advanced-skill --global
```

## Structure

```text
javascript-advanced-skill/
├── SKILL.md
├── references/
│   ├── async-and-concurrency.md
│   ├── binary-and-atomics.md
│   ├── functions-and-scope.md
│   ├── metaprogramming.md
│   └── objects-and-classes.md
├── LICENSE
└── README.md
```

## License

MIT
