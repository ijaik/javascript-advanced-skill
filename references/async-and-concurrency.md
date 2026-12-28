# JavaScript Asynchronous Programming and Concurrency

Reference guide for the Event Loop, callbacks, Promises, `async`/`await`, concurrent combinators and limiting, Fetch API, debugging, `AbortController`, Web Workers, and concurrency vs parallelism.

## 1. Execution Model and Event Loop

JavaScript executes one task at a time on a single main thread. Long synchronous loops block timers, user events, and browser repaints.

### Event Loop Queues and Repainting

JavaScript schedules completed async work into two main queues:

| Queue                      | Priority                                                                               | Examples                                                                            |
| -------------------------- | -------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| **Microtask Queue**        | Higher (drained until empty at microtask checkpoints, including after each task)       | `Promise.then()`, `catch()`, `finally()`, `await` continuations, `queueMicrotask()` |
| **Task (Macrotask) Queue** | Lower (simplified browser model: one task per turn; scheduling varies across runtimes) | `setTimeout()`, `setInterval()`, DOM click/input events, messages                   |

Execution order example:

```js
console.log("A");
setTimeout(() => console.log("B"), 0);
Promise.resolve().then(() => console.log("C"));
console.log("D");
// Output: A, D, C, B
```

DOM rendering rule: Updating the DOM (`element.innerHTML = ...`) mutates the DOM tree immediately. The browser processes microtasks whenever a **microtask checkpoint** occurs (for example, when script or callback execution finishes and the call stack becomes empty), not solely once at the end of a task. After a task completes, the microtask queue is drained until empty—including microtasks queued by other microtasks. The browser **may** then perform a rendering update (which may include running `requestAnimationFrame()` callbacks, followed by relevant style calculations, layout, and painting) before processing another task; rendering is not guaranteed after every task and depends on browser scheduling and display refresh requirements. Avoid recursively queuing microtasks, which starves the task queue and rendering. To let a loading indicator paint before heavy work, yield to the Event Loop (or move the heavy work to a Web Worker).

## 2. Callbacks vs Promises vs `async`/`await`

- **Callbacks:** Simple for single events, but nested dependent callbacks create "callback hell" (pyramid of doom) with scattered error handling.
- **Promises:** Represent a future value using three mutually exclusive states:
  - `Pending`: Initial state (neither fulfilled nor rejected).
  - `Fulfilled`: Operation completed successfully with a value.
  - `Rejected`: Operation failed with a reason.
  - **Settled vs Resolved:** A Promise is **settled** when it is either `Fulfilled` or `Rejected` (it settles at most once). A Promise is **resolved** if it is settled **or** "locked in" to match another Promise or thenable's eventual outcome. Once a Promise has been resolved, subsequent attempts to resolve or reject it directly have no effect. However, if it was resolved with a pending Promise or thenable, its eventual state still depends on that adopted outcome.
  - `.then()` registers a fulfillment handler and immediately returns a **new Promise** (enabling flat chaining).
  - `.catch()` handles rejections from any earlier step in the chain.
  - `.finally()` runs on settlement (fulfilled or rejected) for cleanup (such as hiding a spinner).
  - Always `return` nested Promises inside `.then()` so downstream steps wait for them.
  - `Promise.resolve(value)` returns a Promise resolved with `value`—if `value` is a native Promise whose `constructor` matches the current Promise constructor (`C`), it returns that exact same instance; otherwise, it creates a new Promise resolved with `value` (fulfilling with plain values or adopting a thenable/Promise's eventual state). `Promise.reject(reason)` **always** returns a new rejected Promise, even if `reason` is already a Promise.
- **`async`/`await`:** Syntactic sugar over Promises.
  - An `async` function always returns a **new** Promise (plain return values fulfill it; returned Promises are adopted, but unlike `Promise.resolve(p)`, it never returns the same Promise reference).
  - `await` pauses only the current `async` function (never the entire JS runtime) until the Promise settles.
  - Use `await` inside `async` functions or at the top level of ES modules.
  - Handle errors with standard `try...catch...finally`.

```js
const customPromise = new Promise((resolve, reject) => {
  const ok = true;
  if (ok) resolve("Done");
  else reject(new Error("Failed"));
});
```

### Promise Executor Runs Synchronously

The executor callback passed to `new Promise(...)` executes immediately; only `.then()`/`.catch()`/`.finally()` callbacks run asynchronously as microtasks (calling `resolve()` never invokes `.then()` synchronously):

```js
console.log("A");
new Promise((resolve) => {
  console.log("B");
  resolve();
}).then(() => console.log("C"));
console.log("D");
// Output: A, B, D, C
```

### Chaining and Error Propagation

```js
Promise.resolve(10)
  .then((value) => value * 2) // Normal value fulfills next Promise
  .then((value) => Promise.resolve(value + 5)) // Returned Promise is adopted
  .then((result) => console.log(result)) // 25
  .catch((error) => {
    console.error(error);
    return 0; // Returning a value from .catch() recovers the chain
  });
```

- Returning a plain value fulfills the next Promise; returning a Promise makes the next Promise adopt its eventual state.
- Throwing inside any handler rejects the next Promise and skips forward to the nearest `.catch()`.
- Returning a normal value from `.catch()` recovers the chain.

### External Settlement with `Promise.withResolvers()` (ES2024)

When `resolve` or `reject` must be called outside a `new Promise()` executor (such as bridging events or callbacks), use `Promise.withResolvers()`:

```js
const { promise, resolve, reject } = Promise.withResolvers();
setTimeout(() => resolve("Completed"), 1000);
const result = await promise; // inside an async function or ES module
console.log(result);
```

Unlike a `new Promise()` executor (where synchronous throws automatically reject the Promise), errors thrown in ordinary code after `Promise.withResolvers()` returns remain synchronous exceptions unless you catch and forward them to `reject()`:

```js
const { promise, resolve, reject } = Promise.withResolvers();
try {
  performSetup();
  resolve("Completed");
} catch (error) {
  reject(error);
}
await promise; // inside an async function or ES module
```

## 3. Running Independent Async Tasks Concurrently

`async`/`await` improves readability, **not** concurrency. Avoid sequential `await` calls when operations are independent:

```js
// Sequential: second request waits for the first to finish
const user = await getUser();
const posts = await getPosts();

// Concurrent: both start immediately
const [user2, posts2] = await Promise.all([getUser(), getPosts()]);
```

```js
// Concurrent fetching with Promise.all
async function loadDashboard() {
  const [customerRes, productsRes] = await Promise.all([
    fetch("customer.json"),
    fetch("products.json"),
  ]);

  if (!customerRes.ok || !productsRes.ok) {
    throw new Error(`HTTP ${customerRes.status} / ${productsRes.status}`);
  }

  const [customer, products] = await Promise.all([
    customerRes.json(),
    productsRes.json(),
  ]);

  return { customer, products };
}
```

### Combinator Selection

| Method                     | Behavior                                       | Fails Early?                          | Empty Iterable                      | Use Case                         |
| -------------------------- | ---------------------------------------------- | ------------------------------------- | ----------------------------------- | -------------------------------- |
| `Promise.all(iter)`        | Waits for all to fulfill                       | Yes (on first rejection)              | Already fulfilled (`[]`)            | All resources required           |
| `Promise.allSettled(iter)` | Waits for all to settle                        | No                                    | Already fulfilled (`[]`)            | Partial failures acceptable      |
| `Promise.any(iter)`        | Resolves with first fulfilled                  | Only if all reject (`AggregateError`) | Already rejected (`AggregateError`) | Fastest successful mirror/server |
| `Promise.race(iter)`       | Settles with first settled (fulfill or reject) | Yes, if first rejects                 | Remains pending forever             | Request timeouts and races       |

`Promise.all()` and `Promise.allSettled()` preserve **input order** in their returned arrays regardless of completion order. `Promise.any()` fulfills with the **first fulfilled** input; if all inputs reject, `AggregateError.errors` contains rejection reasons in **input order**, not rejection-completion order:

```js
const results = await Promise.all([slowTask(), fastTask()]);
// results[0] always belongs to slowTask()
// results[1] always belongs to fastTask()
```

Important: **Promise combinators do not cancel underlying work.** When `Promise.all()` rejects (or `Promise.race()`/`Promise.any()` settles early), remaining `fetch()` calls and async operations keep running unless canceled independently with `AbortController`.

When every input to `Promise.any()` rejects, it rejects with an `AggregateError` whose `.errors` array contains all rejection reasons:

```js
try {
  const fastest = await Promise.any([fetch("/mirror-1"), fetch("/mirror-2")]);
  console.log(fastest);
} catch (error) {
  if (error instanceof AggregateError) {
    console.error(error.errors);
  }
}
```

### Limiting Concurrency

Firing `Promise.all(urls.map(fetch))` on hundreds or thousands of items can overwhelm APIs, browsers, or databases. Bound active work with a fixed-size worker pool:

```js
async function mapWithConcurrency(items, limit, taskFn) {
  if (!Number.isInteger(limit) || limit < 1) {
    throw new RangeError("limit must be a positive integer");
  }
  const results = new Array(items.length);
  let nextIndex = 0;

  async function worker() {
    while (nextIndex < items.length) {
      const index = nextIndex++;
      results[index] = await taskFn(items[index], index);
    }
  }

  const poolSize = Math.min(limit, items.length);
  await Promise.all(Array.from({ length: poolSize }, worker));
  return results;
}
```

Note: If one worker rejects, the returned Promise rejects with that first error, while other workers already running continue. Those remaining workers may also pull and start additional tasks before they finish—no automatic cancellation or stopping occurs. Pass an `AbortSignal` into `taskFn` (or track a shared stop flag) if you need to halt remaining work on error.

## 4. Fetch API and Error Handling

`fetch(url, options)` returns a Promise resolving to a `Response` object.

- **Key `Response` properties:** `ok` (boolean for 2xx), `status` (HTTP code), `statusText`, `url`, `headers`, `bodyUsed`.
- **Body readers (all return Promises and must be awaited):** `text()`, `json()`, `blob()`, `bytes()` (resolves to `Uint8Array`; check runtime compatibility before relying on it—`arrayBuffer()` remains a widely supported alternative), `arrayBuffer()`.
- **Single-use body rule:** A `Response` body stream can generally be consumed only once (`response.bodyUsed` becomes `true`); reading it a second time returns a Promise that rejects with `TypeError` (throws when `await`ed). `response.clone()` creates a second readable copy by teeing the underlying stream. Call `response.clone()` **before** consuming either copy (calling it after `bodyUsed` is `true` throws `TypeError` synchronously). Both copies remain subject to single-use stream semantics, and reading one much faster than the other buffers unread data in memory:

```js
const response = await fetch("/api/data");
const copy = response.clone();
const data = await response.json();
const rawText = await copy.text();
```

- **Critical rule:** `fetch()` only rejects on network failures or aborts, **not** on HTTP error statuses like `404` or `500`. Always check `response.ok`.

```js
// Helper lets errors propagate to the caller's try...catch boundary
async function fetchJson(url, options = {}) {
  const response = await fetch(url, options);
  if (!response.ok) {
    throw new Error(`HTTP ${response.status} ${response.statusText}`);
  }
  if (response.status === 204) {
    return null; // No Content: response.json() would throw
  }
  return response.json();
}
```

Sending JSON with `POST`, method options, and headers:

```js
const response = await fetch("/api/users", {
  method: "POST",
  headers: {
    "Content-Type": "application/json",
  },
  body: JSON.stringify({ name: "John", age: 25 }),
});

if (!response.ok) {
  throw new Error(`HTTP ${response.status}`);
}

const result = await response.json();
```

## 5. Canceling Async Operations with `AbortController`

Use `AbortController` to cancel outdated searches, user-canceled downloads, or timed-out requests.

- Create a **new** `AbortController` for each request (an aborted controller cannot be reused).
- Pass `{ signal: controller.signal }` to `fetch()`.
- Call `controller.abort()` to cancel.
- Distinguish expected cancellations (`controller.signal.aborted` or `err?.name === "AbortError"`) from timeouts (`err?.name === "TimeoutError"` for `AbortSignal.timeout()`) and genuine failures in `catch` (calling `controller.abort(customReason)` rejects with `customReason`, not always an `AbortError`).
- Aborting stops client-side waiting/reading, but does **not** guarantee the server stops or rolls back work already started (important for non-idempotent requests like `POST`).
- For declarative timeouts or combining multiple cancellation signals, prefer `AbortSignal.timeout(ms)` (cannot be canceled early once started; measures active time rather than elapsed wall-clock time, so it can pause in suspended contexts such as a suspended worker or back-forward cache) and `AbortSignal.any([signalA, signalB])` in modern runtimes.

```js
let activeController = null;

async function search(query) {
  if (activeController) {
    activeController.abort();
  }
  const controller = new AbortController();
  activeController = controller;

  try {
    const response = await fetch(`/search?q=${encodeURIComponent(query)}`, {
      signal: controller.signal,
    });
    if (!response.ok) throw new Error(`HTTP ${response.status}`);
    return await response.json();
  } catch (err) {
    if (controller.signal.aborted || err?.name === "AbortError") {
      return null; // Expected cancellation
    }
    throw err;
  } finally {
    if (activeController === controller) {
      activeController = null;
    }
  }
}

// Declarative timeout without manual timer cleanup (rejects with TimeoutError)
async function fetchWithTimeout(url, ms = 5000) {
  const response = await fetch(url, {
    signal: AbortSignal.timeout(ms),
  });
  if (!response.ok) {
    throw new Error(`HTTP ${response.status}`);
  }
  return response.json();
}
```

## 6. Common Async Mistakes and Debugging Checklist

### Top 10 Mistakes to Catch

1. Forgetting `await` on `fetch()` or `response.json()` (produces a pending Promise).
2. Using `await` outside an `async` function or top-level module.
3. Assuming `fetch()` rejects on HTTP 404/500 instead of checking `response.ok`.
4. Assuming callbacks are automatically asynchronous.
5. Blocking the Event Loop with long synchronous loops.
6. Expecting DOM updates to repaint before the current JS task finishes.
7. Running independent `await` calls sequentially instead of in parallel.
8. Using `await` inside `Array.prototype.forEach()` (use `for...of` or `Promise.all(arr.map(...))`).
9. Leaving Promise rejections unhandled (missing `try...catch` or `.catch()`).
10. Expecting `setTimeout(fn, 0)` to execute synchronously before remaining code.

### Async Operations Inside `forEach()`

```js
const numbers = [1, 2, 3];

// Incorrect: forEach() ignores returned Promises and does not await them
numbers.forEach(async (number) => {
  await processNumber(number);
});

// Sequential execution
for (const number of numbers) {
  await processNumber(number);
}

// Concurrent execution
await Promise.all(numbers.map((number) => processNumber(number)));
```

### Debugging Workflow

- Remember JS has no public `promise.state` property; inspect Promise state (`<pending>`, `<fulfilled>`, `<rejected>`) in DevTools console or breakpoints.
- Listen for unhandled and late-handled rejections globally when debugging: `unhandledrejection` / `rejectionhandled` on `globalThis` (`window` or `WorkerGlobalScope`) in browsers, and `unhandledRejection` / `rejectionHandled` on `process` in Node.js.
- Check the browser **Network tab** (URL path, HTTP status code, `Content-Type` header, payload) before assuming a JS bug.
- Log `response.status` and `response.headers.get("content-type")` when parsing fails.
- Place breakpoints or `debugger;` statements directly on `await` lines to inspect resolved values.
- Put UI cleanup (such as hiding loading spinners) in `finally`.

## 7. Web Workers

Web Workers run JavaScript in a separate background thread in browsers so CPU-intensive work does not freeze the UI. In Node.js, use `import { Worker } from "node:worker_threads"` (with `parentPort`) instead of the browser Web Workers API.

### Capabilities and Limitations

- **Supported inside workers:** Calculations, loops, functions, Promises, `fetch()`, `setTimeout()`, `setInterval()`.
- **Not available inside workers:** `document`, `window`, HTML elements, DOM events, `alert()`. Workers must send results back to the main thread to update the UI.

### Lifecycle and Messaging

```js
// main.js
if (typeof Worker !== "undefined") {
  // Classic worker (no ES module `import`); for module workers use:
  // const worker = new Worker("worker.js", { type: "module" });
  let worker = new Worker("worker.js");

  worker.onmessage = (event) => {
    console.log("From worker:", event.data);
  };

  worker.onerror = (error) => {
    // Call error.preventDefault() to suppress the default console error log
    console.error(
      `Worker error in ${error.filename}:${error.lineno}: ${error.message}`,
    );
  };

  worker.postMessage({ limit: 1e8 });

  // Stop immediately from main thread when done or canceled
  // worker.terminate();
  // worker = null;
}
```

```js
// worker.js
self.onmessage = (event) => {
  try {
    const { limit } = event.data;
    let total = 0;
    for (let i = 0; i <= limit; i++) {
      total += i;
      if (limit > 0 && i % 1e7 === 0) {
        self.postMessage({ progress: Math.round((i / limit) * 100) });
      }
    }
    self.postMessage({ result: total });
    self.close(); // Worker terminates itself cleanly
  } catch (err) {
    self.postMessage({ error: err.message });
  }
};
```

Worker rules:

- `type` defaults to `"classic"`. Use `{ type: "module" }` for ES module workers (widely supported in modern browsers; requires a valid JavaScript MIME type from the server).
- `postMessage()` uses structured cloning (non-cloneable values like functions or DOM nodes throw `DataCloneError`). For large binary buffers (`ArrayBuffer`), pass a transfer list (`worker.postMessage(buffer, [buffer])`) to transfer ownership of the `ArrayBuffer` instead of structured-cloning its contents; the original buffer becomes detached (`byteLength` becomes `0`) and can no longer be used by the sender.
- A terminated worker (`worker.terminate()` from main thread or `self.close()` inside worker) cannot be restarted; instantiate a `new Worker(...)` to run again.
- Avoid spawning workers for tiny tasks or creating excessive workers, as each worker consumes memory and startup overhead.

## 8. Concurrency vs Parallelism

These terms are related but not interchangeable:

| Concept                      | Meaning                                                                                             |
| ---------------------------- | --------------------------------------------------------------------------------------------------- |
| **Concurrency**              | Multiple tasks make progress during overlapping periods (not necessarily at the exact same instant) |
| **Parallelism**              | Multiple tasks execute simultaneously on separate cores/threads                                     |
| **Asynchronous programming** | Lets operations finish later without blocking the current execution flow                            |
| **Multithreading**           | Multiple threads execute within the same process                                                    |

- Asynchronous programming does not necessarily mean concurrent execution (you can `await` operations one at a time).
- Concurrency does not necessarily mean parallel execution (tasks can make interleaved progress on a single thread).
- Parallel execution requires simultaneous execution across multiple execution resources (such as CPU cores/threads).
- Multiple `fetch()` calls run **concurrently** via I/O without running JS callbacks simultaneously.
- Multiple Web Workers run CPU-heavy JavaScript **in parallel** across threads/cores.
- `Promise.all()` coordinates concurrent operations on the existing thread — it does **not** create extra JS threads.
