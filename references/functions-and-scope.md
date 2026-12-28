# JavaScript Advanced Functions and Scope

Reference guide for function definitions, hoisting, callbacks, `this` binding, explicit context methods (`call`, `apply`, `bind`), IIFEs, and closures.

## 1. Function Definitions and Hoisting

JavaScript supports several ways to define functions:

```js
// Function Declaration (hoisted)
function multiply(x, y) {
  return x * y;
}

// Function Expression - Anonymous (not hoisted as callable before initialization)
const multiplyAnon = function (x, y) {
  return x * y;
};

// Function Expression - Named (name is scoped inside the function body only)
const multiplyNamed = function calc(x, y) {
  return x * y;
};

// Arrow Function
const multiplyArrow = (x, y) => x * y;

// Object Method Shorthand
const mathObj = {
  multiply(x, y) {
    return x * y;
  },
};

// Function Constructor (rarely needed; avoid `new Function` unless generating code dynamically)
const multiplyDynamic = new Function("x", "y", "return x * y");
```

### Function Declaration vs Function Expression

| Aspect      | Function Declaration                                                                                                                                     | Function Expression                                                                                                                                                           |
| ----------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Syntax      | Statement starting with `function` and a required name                                                                                                   | Part of an expression or assignment; can be anonymous                                                                                                                         |
| Hoisting    | Fully hoisted to the top of its function/script scope (block-scoped in strict mode; legacy Annex B rules in non-strict mode); callable before definition | Variable binding may hoist (`var` initializes to `undefined`; `let`/`const` enter TDZ), but the function value is not assigned until reached; calling earlier throws an error |
| Common Uses | General-purpose named functions available across a scope                                                                                                 | Callbacks, IIFEs, conditional assignment, object properties                                                                                                                   |

### Functions as Values and Objects

- Functions are first-class values: they can be stored in variables, passed as arguments, returned from other functions, and used in expressions.
- `typeof fn` returns `"function"`, but functions are objects with properties and methods:
  - `arguments.length` inside a non-arrow function returns the number of arguments actually passed.
  - `fn.toString()` returns the function's source code as a string (or a placeholder like `function () { [native code] }` for built-in and bound functions).

## 2. Callbacks

A callback is a function passed as an argument to another function to be invoked later. Callbacks themselves are neither synchronous nor asynchronous; the receiving function or API controls when they run.

- **Synchronous callbacks:** Run immediately before the outer function returns. Built-in array methods (`forEach`, `map`, `filter`, `reduce`, `sort`) use synchronous callbacks.
- **Asynchronous callbacks:** Run later when a timer expires, an event fires, or an async API finishes (for example, `setTimeout`, DOM `addEventListener`).
- **Sequence control:** Passing a callback decouples computation from presentation so callers decide what happens with a result.

```js
function calculate(num1, num2, onResult) {
  const sum = num1 + num2;
  onResult(sum);
}

// Pass the function reference without parentheses
calculate(5, 5, console.log);
```

Rule: Never append `()` when passing a callback reference (`addEventListener("click", displayDate)` is right; `displayDate()` calls it immediately).

## 3. The `this` Keyword

`this` is a keyword (not a reassignable variable) whose value is determined at call time (except in arrow functions, which capture `this` lexically).

### How `this` Resolves

- **Object method (`person.fullName()`):** Refers to the owning object (`person`).
- **Constructor call (`new Fn()`):** Refers to the newly created instance (overrides even `bind()`).
- **Regular function (non-strict script):** Refers to the global object (`globalThis` — `window` in browsers, `global` in Node.js).
- **Regular function (strict mode, class bodies, ES modules):** `undefined`.
- **Global scope (script top level, strict or non-strict):** Refers to `globalThis`. At top level of an **ES module** (`.mjs` or `<script type="module">`), `this` is `undefined`; in a Node.js CommonJS module, top-level `this` is `module.exports`.
- **HTML event handlers (`onclick="this.innerHTML='Clicked!'"`):** Refers to the HTML element; in `addEventListener` with a regular function, `this` is `event.currentTarget` (the listener's element), not necessarily `event.target`.
- **Explicit binding (`call`, `apply`, `bind`):** Refers to the explicitly supplied value (coerced/boxed only when calling non-strict functions; see Section 4).
- **Arrow functions:** No own `this` binding; inherits `this` from the enclosing lexical scope.

### Precedence Order (Highest to Lowest)

1. `new` binding
2. `bind()`
3. `apply()` / `call()`
4. Object method call
5. Default binding / global top level (`globalThis` in classic scripts even in strict mode, `module.exports` in Node.js CommonJS top level; `undefined` in ES module top level and in regular functions under strict mode, class bodies, or ES modules)

### Cross-Environment Global Object: `globalThis`

Introduced in ES2020 (ES11), `globalThis` provides a single standard reference to the global object across browsers (`window`), Node.js (`global`), and Web Workers (`self`).

### Arrow Functions and `this`

- Avoid arrow functions as top-level object methods because `this` will not point to the object.
- Arrow functions are useful _inside_ regular object methods when returning callbacks or nested functions that need to preserve the method's `this`.

```js
const person = {
  firstName: "John",
  // Good: regular method returning an arrow function that captures `this`
  createGreeter() {
    return () => `Hello, ${this.firstName}`;
  },
};
```

## 4. Explicit Binding: `call()`, `apply()`, and `bind()`

Use these methods to control `this` explicitly and borrow methods between objects.

### `call(thisArg, arg1, arg2, ...)`

- Executes immediately with a specific `this` and comma-separated arguments.
- Does not create a new function.

```js
const person = {
  fullName(city, country) {
    return `${this.firstName} ${this.lastName}, ${city}, ${country}`;
  },
};
const user = { firstName: "John", lastName: "Doe" };

person.fullName.call(user, "Oslo", "Norway");
```

### `apply(thisArg, [arg1, arg2, ...])`

- Identical to `call()`, except arguments are passed as a single array (or array-like object).
- Useful when arguments are already in an array (for example, `Math.max.apply(null, numbers)`, though spread syntax `Math.max(...numbers)` is the modern alternative).
- When the called function is non-strict, passing `null` or `undefined` as `thisArg` to `call()`, `apply()`, or `bind()` falls back to `globalThis` and primitives are boxed; when the called function is strict, the value is passed as-is.

### `bind(thisArg, arg1, arg2, ...)`

- Does **not** execute immediately; returns a new function with `this` permanently bound (leaving the original function unchanged), except when the bound function is invoked with `new`.
- Essential for preserving `this` when passing object methods as callbacks (such as `setTimeout(person.display.bind(person), 3000)`).
- Supports **partial application** by fixing leading arguments:

```js
function multiply(a, b) {
  return a * b;
}
const double = multiply.bind(null, 2);
double(5); // 10
```

## 5. Self-Invoking Functions (IIFEs)

An Immediately Invoked Function Expression (IIFE) defines and executes a function expression immediately to create an isolated private scope and avoid polluting the global scope.

```js
// Anonymous IIFE with parameter and return value
const result = (function (name) {
  return "Hello " + name;
})("John");

// Arrow IIFE
(() => {
  const privateVar = 42;
})();

// Named IIFE (name is only visible inside for recursion)
const fact5 = (function factorial(n) {
  return n <= 1 ? 1 : n * factorial(n - 1);
})(5);
```

- Only function _expressions_ can be self-invoked; wrapping in parentheses converts the function into an expression, and the trailing `()` invokes it.
- **Modern alternative:** ES Modules (`<script type="module">`) and block-scoped `let`/`const` eliminate most historical uses of IIFEs. Use IIFEs mainly for one-time isolated setup expressions or legacy codebases.

## 6. Closures and Private State

A **closure** is formed when an inner function retains access to variables from its outer (lexical) scope even after the outer function has finished executing.

### Scope and Lifetime Basics

- Global variables persist for the lifetime of the page/process and can be modified anywhere.
- Undeclared assignments (for example, `a = 4` without `let`/`const`/`var`) implicitly create globals in non-strict mode and throw an error in strict mode.
- Local variables normally vanish when a function finishes, unless captured by a returned or retained closure.

### Closure Pattern for Private State

```js
function createCounter() {
  let count = 0; // Private to the closure
  return function increment() {
    count += 1;
    return count;
  };
}

const add = createCounter();
add(); // 1
add(); // 2
```

Historical and current uses of closures:

- Private variables and state preservation between calls.
- Functional patterns like currying and memoization.
- Module patterns in pre-ES6 codebases.

### Modern Alternative: Private Class Fields (ES2022)

When building classes, prefer engine-enforced `#` private fields over closure-based privacy (unlike `_prefix` conventions or TypeScript `private`, `#` fields are truly inaccessible outside the class body). Closures remain useful for lightweight factory functions without classes:

```js
class Counter {
  #count = 0;

  increment() {
    this.#count += 1;
    return this.#count;
  }
}
```
