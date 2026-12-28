# JavaScript Binary Data and Shared Memory Concurrency

Reference guide for Typed Arrays, `ArrayBuffer`, `DataView`, `SharedArrayBuffer`, and `Atomics`.

## 1. Typed Arrays

Typed Arrays provide fixed-type views over raw binary memory (`ArrayBuffer` or `SharedArrayBuffer`). Views can be **fixed-length** (sized at creation) or **length-tracking** (reflecting growth/shrinkage of a resizable or growable buffer). They offer C-like efficiency for WebGL, Canvas (`imageData.data`), File APIs, Media APIs, WebSockets, and `fetch().then(r => r.arrayBuffer())`.

```js
const rb = new ArrayBuffer(8, { maxByteLength: 32 });
const fixed = new Uint8Array(rb, 0, 4); // Fixed-length view
const tracking = new Uint8Array(rb); // Length-tracking view
rb.resize(16);
console.log(fixed.length); // 4
console.log(tracking.length); // 16
```

### Typed Array Types

| Type                | Bytes | Range / Precision                                       | Notes                                                                                                     |
| ------------------- | ----- | ------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| `Int8Array`         | 1     | -128 to 127                                             | Signed 8-bit integer                                                                                      |
| `Uint8Array`        | 1     | 0 to 255                                                | Unsigned 8-bit integer (wraps via lowest 8 bits)                                                          |
| `Uint8ClampedArray` | 1     | 0 to 255                                                | Clamps to 0–255 and rounds fractional values to nearest integer, ties to even (used by Canvas pixel data) |
| `Int16Array`        | 2     | -32768 to 32767                                         | Signed 16-bit integer                                                                                     |
| `Uint16Array`       | 2     | 0 to 65535                                              | Unsigned 16-bit integer                                                                                   |
| `Int32Array`        | 4     | -2147483648 to 2147483647                               | Signed 32-bit integer                                                                                     |
| `Uint32Array`       | 4     | 0 to 4294967295                                         | Unsigned 32-bit integer                                                                                   |
| `BigInt64Array`     | 8     | -2^63 to 2^63 - 1                                       | Signed 64-bit BigInt                                                                                      |
| `BigUint64Array`    | 8     | 0 to 2^64 - 1                                           | Unsigned 64-bit BigInt                                                                                    |
| `Float16Array`      | 2     | -65504 to 65504 (~3–4 significant decimal digits)       | Half-precision float (ES2025; feature-detect runtime support)                                             |
| `Float32Array`      | 4     | -3.4e38 to 3.4e38 (~6–7 significant decimal digits)     | Single-precision float                                                                                    |
| `Float64Array`      | 8     | -1.8e308 to 1.8e308 (~15–17 significant decimal digits) | Double-precision float (standard JS number format)                                                        |

Note: Integer assignments apply numeric conversion and modulo wrapping (except `Uint8ClampedArray`). Binary floating-point views (`Float16Array`, `Float32Array`, `Float64Array`) can introduce rounding errors and are unsuitable for exact decimal arithmetic.

```js
// Uint8ClampedArray rounds ties to even and clamps out-of-range values
const clamped = new Uint8ClampedArray([-10, 0, 1.4, 1.5, 2.5, 3.5, 256]);
console.log([...clamped]); // [0, 0, 1, 2, 2, 4, 255]

// Feature-detect ES2025 Float16 support instead of assuming a runtime version
if (typeof Float16Array !== "undefined") {
  console.log("Float16Array supported");
}
if (typeof DataView.prototype.getFloat16 === "function") {
  console.log("DataView Float16 supported");
}
```

### Creating and Inspecting Typed Arrays

```js
const a = new Uint8Array(5); // 5 zero-initialized bytes
const b = new Uint8Array([0, 1, 2, 3, 4]); // From array
const c = Uint8Array.of(0, 1, 2, 3, 4); // From arguments
const d = Int16Array.from("12345"); // From iterable

d.constructor.name; // "Int16Array"
d.BYTES_PER_ELEMENT; // 2
Array.isArray(d); // false (Typed Arrays are not standard Arrays)
```

### Supported vs Unsupported Array Methods

- **Supported:** `forEach`, `map`, `filter`, `reduce`, `reduceRight`, `every`, `some`, `find`, `findIndex`, `findLast`, `findLastIndex`, `includes`, `indexOf`, `lastIndexOf`, `at`, `copyWithin`, `fill`, `reverse`, `set`, `slice`, `sort`, `subarray`, `join`, `toLocaleString`, `toString`, `toReversed`, `toSorted`, `with`.
- **Not supported (different API from `Array`):** `pop`, `push`, `shift`, `unshift`, `splice`, `flat`, `flatMap`, `concat`, `toSpliced`. Even when backed by a resizable buffer, Typed Arrays do not expose dynamic `Array` mutators.
- **Memory sharing rule:** `subarray(start, end)` returns a zero-copy view sharing the **same** underlying buffer; `slice(start, end)` (like `filter()`) allocates and copies into a **new** buffer.

```js
const original = new Uint8Array([10, 20, 30, 40]);
const shared = original.subarray(1, 3);
const copied = original.slice(1, 3);
shared[0] = 99;
copied[1] = 88;
console.log([...original]); // [10, 99, 30, 40]
console.log([...copied]); // [20, 88]
```

- **Sorting and BigInt elements:** `sort()` (and `toSorted()`) sorts Typed Arrays **numerically** by default (unlike `Array.prototype.sort()`, which sorts lexicographically as strings). `BigInt64Array` and `BigUint64Array` store `BigInt` values, not ordinary `Number`s.

```js
const numbers = new Uint8Array([100, 2, 30]);
numbers.sort();
console.log([...numbers]); // [2, 30, 100]

const big = new BigInt64Array([10n, 20n]);
console.log(big[0]); // 10n
```

### Multiple Views, `byteOffset`, `byteLength`, and `length`

```js
// Two views sharing the same underlying memory (result depends on platform byte order)
const sharedBuf = new ArrayBuffer(8);
const bytes = new Uint8Array(sharedBuf);
const integers = new Uint16Array(sharedBuf);
bytes[0] = 255;
console.log(integers[0]); // 255 on little-endian; 65280 on big-endian

// Sliced view metadata (crucial for subarrays and pooled Node.js Buffers)
const buffer = new ArrayBuffer(16);
const view = new Uint8Array(buffer, 4, 8);
console.log(view.byteOffset); // 4 (starting byte position in buffer)
console.log(view.byteLength); // 8 (bytes occupied by the view)
console.log(view.length); // 8 (element count; differs from byteLength for multi-byte types)
```

## 2. `ArrayBuffer` and UTF-8 String Conversion

An `ArrayBuffer` represents a block of raw binary memory (`buffer.byteLength`). It is fixed-length by default, but can be created as resizable by specifying `maxByteLength`. You cannot read or write directly to an `ArrayBuffer`; you must attach a view (Typed Array or `DataView`).

- `buffer.slice(start, end)` creates a **new** independent `ArrayBuffer` copy (does not share memory).
- `ArrayBuffer.isView(x)` returns `true` for Typed Arrays and `DataView` instances.
- Modern ES2024 additions: resizable buffers (`new ArrayBuffer(size, { maxByteLength })` + `buffer.resize()`), `buffer.transfer()` (moves ownership, detaches the original buffer, and preserves resizability—fixed-length stays fixed-length, resizable stays resizable), `buffer.transferToFixedLength()` (always produces a non-resizable buffer), and `buffer.detached`.

```js
const buffer = new ArrayBuffer(8, { maxByteLength: 16 });
new Uint8Array(buffer)[0] = 42;
const fixed = buffer.transferToFixedLength(12); // Extra bytes are zero-initialized; may exceed maxByteLength
console.log(buffer.detached); // true
console.log(fixed.byteLength); // 12
console.log(fixed.resizable); // false
console.log(new Uint8Array(fixed)[0]); // 42
console.log(new Uint8Array(fixed)[8]); // 0
```

```js
// String <-> ArrayBuffer / ArrayBufferView (UTF-8)
function stringToArrayBuffer(str) {
  return new TextEncoder().encode(str).buffer;
}

function bytesToString(input) {
  // Accepts ArrayBuffer or any Typed Array / DataView (respects byteOffset and byteLength)
  return new TextDecoder().decode(input);
}

const part = new Uint8Array([65, 66, 67, 68]).subarray(1, 3);
console.log(bytesToString(part)); // "BC"
```

Note: `TextEncoder.encode()` always returns a tightly sized `Uint8Array`, so `.buffer` matches the encoded bytes. For arbitrary views (such as `.subarray()` or pooled Node.js `Buffer`s), always respect `view.byteOffset` and `view.byteLength` instead of reading `view.buffer` directly. By default, `TextDecoder` replaces invalid UTF-8 bytes with `U+FFFD`; pass `{ fatal: true }` (`new TextDecoder("utf-8", { fatal: true })`) to throw a `TypeError` on malformed input.

## 3. `DataView` and Endianness

Use `DataView` when working with heterogeneous binary formats (file headers, network packets, C-style structs, WebAssembly interop) where you need mixed numeric types, arbitrary byte offsets, and explicit endianness control.

```js
const buffer = new ArrayBuffer(12);
// Optional slice window: new DataView(buffer, byteOffset, byteLength)
const view = new DataView(buffer);

// Mixed types in a single buffer
view.setUint8(0, 1); // Byte 0: flag
view.setUint16(1, 500, true); // Bytes 1-2: 16-bit uint, little-endian
view.setFloat64(4, 3.14159, true); // Bytes 4-11: 64-bit float, little-endian (byte 3 unused; DataView allows unaligned offsets)

const flag = view.getUint8(0);
const length = view.getUint16(1, true);
const value = view.getFloat64(4, true);
```

### Endianness Rule

- **Typed Arrays vs `DataView`:** Typed Arrays always use the **platform byte order** and require byte offsets to be aligned to element size (e.g., `new Uint16Array(buffer, 1)` throws `RangeError`); `DataView` allows **explicit** byte-order selection and unaligned offsets (essential for binary file formats and network protocols).
- Multi-byte `DataView` methods accept an optional `littleEndian` boolean parameter:
  - `true` = little-endian (least significant byte first; common on modern CPUs).
  - `false` or omitted = big-endian (most significant byte first; common in network protocols).
- Properties: `view.buffer`, `view.byteLength`, `view.byteOffset`.
- Read/Write methods exist for: `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Float16` (ES2025; verify runtime support), `Float32`, `Float64`, `BigInt64`, `BigUint64` (single-byte `Int8`/`Uint8` take no endianness argument).
- **Bounds checking:** Offsets are relative to the `DataView` (not necessarily byte `0` of its underlying buffer). Reading or writing past the view's byte range throws a `RangeError` (e.g., on a 4-byte `DataView`, `view.getUint32(1)` throws `RangeError`).

```js
const bigBuf = new ArrayBuffer(8);
const bigView = new DataView(bigBuf);
bigView.setBigInt64(0, 123456789012345n, true);
console.log(bigView.getBigInt64(0, true)); // 123456789012345n
```

## 4. `SharedArrayBuffer` and `Atomics`

`SharedArrayBuffer` lets the main thread and Web Workers share the same underlying memory instead of copying data. Browser environments generally require cross-origin isolation, commonly configured with `Cross-Origin-Opener-Policy: same-origin` and `Cross-Origin-Embedder-Policy: require-corp` or `credentialless`. Node.js does not require COOP/COEP headers for `SharedArrayBuffer`.

```js
if (
  typeof SharedArrayBuffer !== "undefined" &&
  globalThis.crossOriginIsolated
) {
  console.log("Shared memory available");
} else {
  console.log("Shared memory unavailable");
}
```

### Growable `SharedArrayBuffer` vs Resizable `ArrayBuffer`

```js
const shared = new SharedArrayBuffer(8, { maxByteLength: 32 });
shared.grow(16); // New bytes are initialized to 0; shrinking throws RangeError
console.log(shared.byteLength); // 16
console.log(shared.growable); // true
```

Length-tracking views over a growable `SharedArrayBuffer` reflect `grow()`, while fixed-length views keep their original length.

| Property                  | `ArrayBuffer`                       | `SharedArrayBuffer`  |
| ------------------------- | ----------------------------------- | -------------------- |
| Memory model              | Single-owner                        | Shared across agents |
| Resize method             | `resize()`                          | `grow()`             |
| Can shrink?               | Yes (if resizable)                  | No                   |
| Resizable property        | `resizable`                         | `growable`           |
| Transfer ownership        | Yes                                 | No                   |
| Atomic operations         | Yes                                 | Yes                  |
| Cross-agent shared access | No (sent via copy or transfer only) | Yes                  |

`Atomics` provides indivisible (atomic) operations on supported integer Typed Arrays backed by **either** `SharedArrayBuffer` or ordinary `ArrayBuffer` (`Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `BigInt64`, `BigUint64` — not `Uint8ClampedArray` or `Float*Array`). Using `Atomics` on an ordinary `ArrayBuffer` does not share it across agents; only `SharedArrayBuffer` enables cross-agent coordination. Multi-operation sequences are not automatically atomic—protect compound state changes with `compareExchange()` or explicit synchronization. `Atomics.wait()`, `Atomics.waitAsync()`, and `Atomics.notify()` accept **only** `Int32Array` and `BigInt64Array`; `wait()` and `waitAsync()` require a `SharedArrayBuffer` (throwing `TypeError` on a non-shared `ArrayBuffer`), whereas `notify()` returns `0` on a non-shared `ArrayBuffer`.

### `Atomics` Reference

| Method                                                     | Behavior                                                                                                                                                      | Return Value                                                                                                                                                                                              |
| ---------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `Atomics.load(arr, idx)`                                   | Atomic read                                                                                                                                                   | Current value                                                                                                                                                                                             |
| `Atomics.store(arr, idx, val)`                             | Atomic write                                                                                                                                                  | Stored value                                                                                                                                                                                              |
| `Atomics.add(arr, idx, val)`                               | Atomic addition                                                                                                                                               | Old value                                                                                                                                                                                                 |
| `Atomics.sub(arr, idx, val)`                               | Atomic subtraction                                                                                                                                            | Old value                                                                                                                                                                                                 |
| `Atomics.and(arr, idx, val)`                               | Atomic bitwise AND                                                                                                                                            | Old value                                                                                                                                                                                                 |
| `Atomics.or(arr, idx, val)`                                | Atomic bitwise OR                                                                                                                                             | Old value                                                                                                                                                                                                 |
| `Atomics.xor(arr, idx, val)`                               | Atomic bitwise XOR                                                                                                                                            | Old value                                                                                                                                                                                                 |
| `Atomics.exchange(arr, idx, val)`                          | Atomic swap                                                                                                                                                   | Old value                                                                                                                                                                                                 |
| `Atomics.compareExchange(arr, idx, expected, replacement)` | Replaces only if current value equals `expected`                                                                                                              | Old value                                                                                                                                                                                                 |
| `Atomics.wait(arr, idx, expected, timeout?)`               | Blocking wait while `arr[idx] === expected` (only in agents where blocking is permitted; not usable on the browser main thread; `Int32Array`/`BigInt64Array`) | `"ok"`, `"not-equal"`, or `"timed-out"`                                                                                                                                                                   |
| `Atomics.waitAsync(arr, idx, expected, timeout?)`          | Non-blocking wait (ES2024; safe on main thread; `Int32Array`/`BigInt64Array` on `SharedArrayBuffer`)                                                          | `{ async: false, value: "not-equal" \| "timed-out" }` (`"timed-out"` when `timeout <= 0`, since negative timeouts clamp to `0`) or `{ async: true, value: Promise<"ok" \| "timed-out"> }` (never rejects) |
| `Atomics.notify(arr, idx, count?)`                         | Wakes waiting agents at `idx` (`count` is optional; if omitted, wakes all waiting agents; `Int32Array`/`BigInt64Array`)                                       | Number of waiting agents actually woken (may be fewer than requested `count`; `0` on non-shared `ArrayBuffer`)                                                                                            |
| `Atomics.isLockFree(size)`                                 | Reports whether atomic operations of `size` bytes are lock-free                                                                                               | Boolean                                                                                                                                                                                                   |
| `Atomics.pause()`                                          | Micro-wait CPU hint for spin loops (not a synchronization primitive; does not yield or block; check `typeof Atomics.pause === "function"` on older runtimes)  | `undefined`                                                                                                                                                                                               |

| Method                | Behavior                             | Thread Behavior                  |
| --------------------- | ------------------------------------ | -------------------------------- |
| `Atomics.pause()`     | CPU spin-wait hint                   | Does not yield                   |
| `Atomics.wait()`      | Blocks until notification or timeout | Blocks the calling agent         |
| `Atomics.waitAsync()` | Asynchronous wait                    | Does not block the calling agent |
| `Atomics.notify()`    | Wakes waiting agents                 | Does not block                   |

Use spinlocks (`Atomics.pause()`) only when contention and wait times are expected to be very short; avoid unbounded spin loops on the browser main thread because they freeze the page.

### Compare-and-Exchange (`Atomics.compareExchange()`)

Updates the value only when the current value matches `expected` (useful for lock-free synchronization):

```js
const shared = new Int32Array(new SharedArrayBuffer(4));
Atomics.store(shared, 0, 0);
const oldValue = Atomics.compareExchange(shared, 0, 0, 1);
console.log(oldValue); // 0
console.log(Atomics.load(shared, 0)); // 1
```

### Worker Synchronization Example

```js
// main.js
const buffer = new SharedArrayBuffer(4);
const shared = new Int32Array(buffer);
Atomics.store(shared, 0, 0);

const worker = new Worker("worker.js");
worker.postMessage(buffer);

setTimeout(() => {
  Atomics.store(shared, 0, 1);
  Atomics.notify(shared, 0, 1); // Wake 1 waiting worker
}, 1000);
```

```js
// worker.js
self.onmessage = (event) => {
  const shared = new Int32Array(event.data);
  // Passing expected = 0 prevents missed wakeups if main already stored 1.
  // Loop handles spurious wakeups and "not-equal" (by re-checking Atomics.load(shared, 0)); omitting timeout waits indefinitely.
  // "ok" means notified, not necessarily that the condition is satisfied.
  while (Atomics.load(shared, 0) === 0) {
    const result = Atomics.wait(shared, 0, 0, 5000);
    if (result === "timed-out" && Atomics.load(shared, 0) === 0) {
      console.log("Wait timed out");
      return;
    }
  }
  console.log("Value changed:", Atomics.load(shared, 0));
};
```

Constraint: Never call `Atomics.wait()` on the browser's main thread (throws `TypeError`); use `Atomics.waitAsync()` instead. Note that `Atomics.waitAsync()` keeps the main thread responsive to other tasks, while `await result.value` still suspends the surrounding `async` function. Check `result.async` because `value` is a `Promise` only when `result.async === true` (otherwise it is `"not-equal"`, or `"timed-out"` when `timeout === 0`):

```js
async function waitForChange(shared) {
  const result = Atomics.waitAsync(shared, 0, 0);
  const status = result.async ? await result.value : result.value;
  console.log("Wait status:", status); // "ok" or "not-equal" (or "timed-out" if a timeout is passed)
}
```

Use `Atomics` only when low-level multi-threaded synchronization is genuinely required.
