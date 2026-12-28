# JavaScript Advanced Objects and Classes

Reference guide for object creation, mutability, iteration, accessors, property descriptors, protection methods, prototypes, and ES6 classes.

## 1. Object Definitions, Primitives, and Mutability

Almost everything in JavaScript except primitives is an object (objects, arrays, functions, dates, maps, sets, Math).

### The 7 Primitive Types (Immutable)

`string`, `number`, `boolean`, `bigint`, `null`, `undefined`, `symbol`. Primitive values cannot be mutated in place.

### Objects are Mutable and Passed by Reference

Assigning an object variable (`const x = person`) copies the reference, not the object. Mutating `x.age` also mutates `person.age`.

### Ways to Create Objects

- **Object Literal (preferred default):** `const person = { firstName: "John", age: 50 };`
- **`new Object()`:** Equivalent to literal, but verbose; avoid in favor of object literals.
- **`Object.create(proto)`:** Creates a new object whose prototype is `proto`.
- **`Object.fromEntries(iterable)` (ES2019):** Builds an object from an iterable of `[key, value]` pairs.
- **`Object.assign(target, ...sources)`:** Shallow-copies own enumerable properties from one or more source objects into `target` (mutates and returns `target`). Invokes getters and copies their resulting values rather than preserving accessor descriptors; use `structuredClone()` for deep cloning plain data.

## 2. Object Iteration and Grouping

| Method                                  | Purpose                                                                                                                                          | Returns                                            |
| --------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------- |
| `Object.keys(obj)`                      | List own enumerable string-keyed keys                                                                                                            | Array of keys                                      |
| `Object.values(obj)`                    | List own enumerable string-keyed values                                                                                                          | Array of values                                    |
| `Object.entries(obj)`                   | List own enumerable string-keyed `[key, value]` pairs (easy to loop or convert via `new Map(Object.entries(obj))`)                               | Array of `[key, value]` tuples                     |
| `Object.fromEntries(pairs)`             | Inverse of `Object.entries()`                                                                                                                    | New object                                         |
| `Object.groupBy(iterable, cb)` (ES2024) | Group elements by string or symbol key returned from callback (other values coerced to string) without mutating the source                       | Null-prototype object mapping group keys to arrays |
| `for (const key in obj)`                | Loop over enumerable string-keyed properties (including inherited enumerable properties); guard with `Object.hasOwn(obj, key)` for own keys only | Statement                                          |

Note: `Object.groupBy()` returns a null-prototype object (`Object.create(null)`), so calling `grouped.hasOwnProperty(...)` throws a `TypeError`; use `Object.hasOwn(grouped, key)` instead. Use `Map.groupBy()` when group keys are objects or non-strings.

```js
const fruits = [
  { name: "apples", quantity: 300 },
  { name: "kiwi", quantity: 150 },
];
const grouped = Object.groupBy(fruits, ({ quantity }) =>
  quantity > 200 ? "ok" : "low",
);
```

## 3. Object Accessors (Getters and Setters)

Accessors (`get` and `set`) expose computed properties with property-access syntax instead of method-call syntax, helping normalize or validate data.

```js
const person = {
  firstName: "John",
  lastName: "Doe",
  language: "en",
  get fullName() {
    return `${this.firstName} ${this.lastName}`;
  },
  get lang() {
    return this.language.toUpperCase();
  },
  set lang(value) {
    this.language = value.toUpperCase();
  },
};
```

- Access via `person.fullName` and assign via `person.lang = "no"` (no parentheses).
- Avoid unnecessary getters/setters when a simple data property suffices.

## 4. Property Management and Descriptors

Every property has metadata attributes: `value`, `writable`, `enumerable`, and `configurable` (or `get`/`set` for accessor properties).

### Key Management Methods

- `Object.defineProperty(obj, prop, descriptor)`: Add or modify a single property, its metadata, or its getter/setter.
- `Object.defineProperties(obj, descriptors)`: Add or modify multiple properties at once.
- `Object.getOwnPropertyDescriptor(obj, prop)` / `Object.getOwnPropertyDescriptors(obj)`: Inspect descriptor metadata.
- `Object.getOwnPropertyNames(obj)`: Returns **all** own string property names, including non-enumerable ones (unlike `Object.keys()`, which only returns enumerable keys).
- `Object.getPrototypeOf(obj)`: Access the object's prototype.

```js
const counter = { _count: 0 };
Object.defineProperty(counter, "count", {
  get() {
    return this._count;
  },
  set(value) {
    if (value >= 0) this._count = value;
  },
  enumerable: true,
  configurable: true,
});
```

Descriptor rules:

- When creating a **new** property with `Object.defineProperty()` or `Object.defineProperties()`, `writable`, `enumerable`, and `configurable` all default to **`false`** (opposite of object literal assignment, where all three default to `true`).
- `writable: false` makes the property read-only.
- `enumerable: false` hides the property from `Object.keys()` and `for...in`.
- `configurable: false` prevents deleting the property, switching between data and accessor descriptors, or reconfiguring its descriptor attributes (except a `writable: true` data property can still change `value` and switch one-way to `writable: false`).

## 5. Object Protection

Protection methods apply to both plain objects and arrays (since arrays are objects). Violations fail silently in non-strict mode and throw a `TypeError` in strict mode.

| Mechanism                       | Prevents Reassignment | Prevents Adding | Prevents Deleting / Reconfiguring | Prevents Modifying Values | Check Method                                 |
| ------------------------------- | --------------------- | --------------- | --------------------------------- | ------------------------- | -------------------------------------------- |
| `const`                         | Yes                   | No              | No                                | No                        | N/A                                          |
| `Object.preventExtensions(obj)` | No                    | Yes             | No                                | No                        | `Object.isExtensible(obj)` (returns `false`) |
| `Object.seal(obj)`              | No                    | Yes             | Yes                               | No                        | `Object.isSealed(obj)`                       |
| `Object.freeze(obj)`            | No                    | Yes             | Yes                               | Yes (shallow)             | `Object.isFrozen(obj)`                       |

Note: `Object.freeze()` is shallow and does **not** prevent mutating nested objects or internal slots such as `Date.prototype.setTime()` or `Map`/`Set` contents.

## 6. Prototypes and Inheritance

Most JavaScript objects (except null-prototype objects such as `Object.create(null)` or `Object.groupBy()` results) inherit properties and methods from a prototype chain culminating in `Object.prototype` (for example, `Array` instances inherit from `Array.prototype` -> `Object.prototype`). Use `Object.create(null)` when you need a prototype-free dictionary object with no inherited keys.

- Adding a property directly to a constructor function (`Person.nationality = "English"`) does not add it to instances; add shared properties/methods to `Person.prototype` instead.
- `delete` does not delete inherited prototype properties on an instance, and deleting a property directly on a prototype affects every object inheriting from it.
- **Safety rule:** Only modify your own prototypes. Never mutate prototypes of standard built-in objects (`Object.prototype`, `Array.prototype`, etc.).

## 7. ES6 Classes

Classes are templates for creating objects. Class bodies always execute in **strict mode**, and unlike function declarations, class declarations are **not hoisted** for early use (they remain in the Temporal Dead Zone like `let`/`const` and throw `ReferenceError` if accessed before declaration).

```js
class Car {
  constructor(brand, year) {
    this._brand = brand;
    this.year = year;
  }

  // Instance method
  age(currentYear = new Date().getFullYear()) {
    return currentYear - this.year;
  }

  // Getter and setter (use backing field like _brand or #brand to avoid recursion)
  get brand() {
    return this._brand;
  }

  set brand(value) {
    this._brand = value;
  }

  // Static method (callable on Car and subclasses, not on instances)
  static describe(carInstance) {
    return `Car: ${carInstance.brand} (${carInstance.year})`;
  }
}

class Model extends Car {
  constructor(brand, year, modelName) {
    super(brand, year); // Must call super() before using `this`
    this.modelName = modelName;
  }

  show() {
    return `${this.brand} ${this.modelName}`;
  }
}
```

Key class rules:

- `constructor()` runs automatically on `new ClassName()`. If omitted, JavaScript supplies an empty default constructor.
- Use `extends` to inherit methods/properties and call `super(...)` in subclass constructors before accessing `this`.
- Getter/setter names cannot collide with the backing property name on `this` (use `#field` or `_field` for storage).
- `static` methods belong to the class itself and are inherited by subclasses (`Car.describe(myCar)` / `Model.describe(myModel)`), not instances (`myCar.describe()` throws a `TypeError`).
