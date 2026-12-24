# JavaScript Execution Context, Lexical Environment & Execution Phases

Every time JavaScript runs a script or calls a function, it creates an **Execution Context** containing a **Lexical Environment**, then runs it in two passes: the **Creation Phase** (allocating variables and functions) and the **Execution Phase** (running code line by line).

## The Big Picture

Think of an **Execution Context** as a temporary workspace box pushed onto the **Call Stack**. Inside that box lives the **Lexical Environment**—the notebook that stores variable names, their values, and a link to the outer scope.

```text
CALL STACK
┌──────────────────────────────────────────────────────────┐
│  Function Execution Context: greet("Ada")                │
│  ┌────────────────────────────────────────────────────┐  │
│  │ Lexical Environment (greet)                        │  │
│  │  • Environment Record (local variables)            │  │
│  │      name: "Ada", prefix: "Hi"                     │  │
│  │  • Outer reference ──────────────┐                 │  │
│  └──────────────────────────────────┼─────────────────┘  │
│  • this binding                     │                    │
└─────────────────────────────────────┼────────────────────┘
                                      ▼
┌──────────────────────────────────────────────────────────┐
│  Global Execution Context (created first when file runs) │
│  ┌────────────────────────────────────────────────────┐  │
│  │ Lexical Environment (global)                       │  │
│  │  • Environment Record                              │  │
│  │      greeting: "Hello", greet: <fn>                │  │
│  │  • Outer reference: null                           │  │
│  └────────────────────────────────────────────────────┘  │
│  • this binding (window in browsers / globalThis)        │
└──────────────────────────────────────────────────────────┘
```

## What Each Piece Actually Is

- **Execution Context:** The active runtime box for one unit of running code. JavaScript creates one **Global Execution Context (GEC)** when the script starts, and a fresh **Function Execution Context (FEC)** each time a function is invoked (not when it is defined).
- **Lexical Environment:** The scope structure attached to that context (and also created when entering a `{ ... }` block with `let` or `const`). It holds two parts:
  - **Environment Record:** The table mapping variable, parameter, and function names to their bindings. In spec terms, a context keeps a `VariableEnvironment` (for `var` and top-level function declarations) alongside a `LexicalEnvironment` (for `let`, `const`, `class`, and block scopes).
  - **Outer Environment Reference:** A pointer to the Lexical Environment where the code was **written** in the source file—not where it was called. Walking this chain of pointers is scope lookup.
- **`this` Binding:** Determined at call time for regular functions (whereas arrow functions skip creating their own `this` and look it up through the outer Lexical Environment like a regular variable).

## When Each Phase Runs (Step-by-Step Trace)

```js
var greeting = "Hello";
let punctuation = "!";

function greet(name) {
  let prefix = "Hi";
  return `${prefix}, ${name}${punctuation}`;
}

const message = greet("Ada");
```

1. **Global Creation Phase** (happens right after parsing, before line 1 executes):
   - The Global Execution Context and its Global Lexical Environment are created and pushed onto the Call Stack.
   - `var greeting` is registered and initialized to `undefined`.
   - `let punctuation` and `const message` are registered as **uninitialized** in the **Temporal Dead Zone (TDZ)**—reading them before their line runs throws a `ReferenceError`.
   - `function greet` is registered and immediately points to the full function object in heap memory, which stores its internal `[[Environment]]` link pointing to the Global Lexical Environment.

   ```text
   After Global Creation Phase:
     greeting    -> undefined
     punctuation -> <uninitialized (TDZ)>
     greet       -> <fn greet> ([[Environment]] -> Global LE)
     message     -> <uninitialized (TDZ)>
   ```

2. **Global Execution Phase** (runs top to bottom):
   - Line 1 assigns `greeting = "Hello"`.
   - Line 2 assigns `punctuation = "!"` (leaves TDZ).
   - Line 4 skips over the `greet` body because it was already set up during creation.
   - Line 9 calls `greet("Ada")`, pausing the Global Execution Phase until `greet` finishes.

3. **`greet` Creation Phase** (triggered by the call `greet("Ada")`):
   - A new Function Execution Context and Lexical Environment are created and pushed onto the top of the Call Stack.
   - Its outer reference is copied from `greet`'s saved `[[Environment]]` (the Global Lexical Environment).
   - Parameter `name` is initialized to `"Ada"`.
   - Local `let prefix` is registered as `<uninitialized (TDZ)>`.

4. **`greet` Execution Phase**:
   - `prefix` is assigned `"Hi"` (leaves TDZ).
   - To build `` `\${prefix}, name{punctuation}` ``, JavaScript checks `greet`'s Environment Record first (finds `prefix` and `name`), does not find `punctuation`, and follows the outer reference to Global (finds `"!"`).
   - `"Hi, Ada!"` is returned. `greet`'s Execution Context is popped off the Call Stack.

5. **Back in Global Execution Phase**:
   - `message` receives `"Hi, Ada!"` (leaves TDZ).
   - Once no synchronous code remains, the Global Execution Context finishes. (If `greet` had returned an inner function, that inner function's `[[Environment]]` would keep `greet`'s Lexical Environment alive in heap memory even after the context was popped—which is how closures work.)

## Quick Comparison of Declarations in the Creation Phase

| Declaration | Scope record | State before its line runs | Early read result |
| --- | --- | --- | --- |
| `var x = 1` | Variable / function scope | `undefined` | `undefined` |
| `let x = 1` | Lexical (block/function/global) | `<uninitialized>` (TDZ) | `ReferenceError` |
| `const x = 1` | Lexical (block/function/global) | `<uninitialized>` (TDZ) | `ReferenceError` |
| `function f() {}` | Function / global (block rules vary) | Full function object | Callable immediately |



# 1. VAR VS LET VS CONST

> "I look at three things: scope, initialization and reassignment. `var` is function-scoped, while `let` and `const` are block-scoped.
>
> All three are hoisted, meaning the engine registers them when it creates the scope. The difference is initialization. `var` starts as `undefined`, so ordering bugs can fail silently. `let` and `const` stay uninitialized in the Temporal Dead Zone until execution reaches the declaration, so early access fails fast with a `ReferenceError`.
>
> On reassignment, `var` and `let` allow it and `const` doesn't. But `const` locks the binding, not the value, so you can still mutate its objects and arrays. That matters in React: if you mutate state and set the same reference, `Object.is` sees no change and React can skip the re-render. I create new references for updates, and use `Object.freeze` for shallow runtime protection or TypeScript's `readonly` and `as const` for compile-time safety.
>
> Scoping also explains the classic async loop bug. With `var`, every delayed callback shares one binding and reads its final value. `let` creates a new binding per iteration, so we no longer need the IIFE workaround.
>
> Similarly, `const` works in `for...of` and `for...in` because each iteration gets a new binding. In a classic `for` loop, `i++` on a `const` throws a `TypeError` because it's a reassignment.
>
> Inside React components, `const` signals that a value, handler or hook result won't be rebound during that render. It doesn't prevent stale closures: a callback from an earlier render can still see old values.
>
> As a team standard, I default to `const`, use `let` when reassignment is needed and avoid `var`. ESLint's `no-var` and `prefer-const`, along with TypeScript, keep code reviews focused on architecture instead of style."

# JavaScript Scope, Hoisting, TDZ & Closures (`var`, `let`, `const`)

Predict the output of each snippet before expanding the answer. In an interview, state the **output** first, name the **rule** behind it (scope, hoisting, TDZ, or closure), and finish with how you prevent it (**strict mode**, **ESLint**, or **TypeScript**).

---

## 1. Shadowing and the TDZ

**Input:**

```js
let x = 1;
{ console.log(x); let x = 2; }
```

**Question:** What does this log, and why doesn't it read the outer `x`?

<details>
<summary>Show Output &amp; Explanation</summary>

* **Output:** `ReferenceError: Cannot access 'x' before initialization`
* **Explanation:** **Block scoping, shadowing, and the Temporal Dead Zone (TDZ).** Entering `{ ... }` registers the inner `let x` for the entire block right away, shadowing the outer `let x = 1`. Because `console.log(x)` runs before `let x = 2` executes, `x` is still uninitialized in the TDZ and throws instead of falling back to the outer binding.
* **Prevention:** Enable ESLint's `no-shadow` (or `@typescript-eslint/no-shadow`).

</details>

---

## 2. `typeof` in the TDZ

**Input:**

```js
console.log(typeof a);
console.log(typeof b);
let b = 1;
```

**Question:** What are the two lines of output (or errors)?

<details>
<summary>Show Output &amp; Explanation</summary>

* **Output:** `"undefined"`, then `ReferenceError: Cannot access 'b' before initialization`
* **Explanation:** **Undeclared lookup vs. TDZ binding.** `typeof` safely returns `"undefined"` when an identifier (`a`) does not exist in any reachable scope. Because `let b = 1` creates a lexical binding for `b` across the whole block, `b` exists in the TDZ before its declaration line, and `typeof` intentionally throws on TDZ reads.
* **Prevention:** Declare variables at the top of their block and enable ESLint's `no-use-before-define`.

</details>

---

## 3. Hoisting inside a function

**Input:**

```js
var x = 1;
function f() {
  console.log(x);
  if (false) { var x = 2; }
}
f();
```

**Question:** What does calling `f()` log when the `if` branch never runs?

<details>
<summary>Show Output &amp; Explanation</summary>

* **Output:** `undefined`
* **Explanation:** **Function-scoped hoisting of `var`.** `var` ignores block boundaries like `if (false) { ... }`. Before `f()` executes its first line, JavaScript creates a function-local `x` initialized to `undefined`, which shadows the outer `var x = 1` even though the assignment never runs.
* **Prevention:** Enforce `no-var` and `prefer-const` in ESLint.

</details>

---

## 4. Function vs. `var` hoisting

**Input:**

```js
console.log(typeof a);
var a = 1;
function a() {}
console.log(typeof a);
```

**Question:** What does each `typeof a` print?

<details>
<summary>Show Output &amp; Explanation</summary>

* **Output:** `"function"`, then `"number"`
* **Explanation:** **Creation-phase initialization vs. execution-phase assignment.** During hoisting, `function a() {}` creates `a` and initializes it to the function object. The hoisted declaration of `var a` sees `a` already exists and leaves it intact rather than resetting it to `undefined`. Later, during line-by-line execution, `a = 1` overwrites `a` with a number.
* **Prevention:** Ban `var` (`no-var`), disallow redeclarations (`no-redeclare`), and avoid reusing function names for variables.

</details>

---

## 5. Chained assignment

**Input:**

```js
(function () { var a = b = 5; })();
console.log(typeof a, typeof b);
```

**Question:** What is logged in sloppy mode versus strict mode or ES modules?

<details>
<summary>Show Output &amp; Explanation</summary>

* **Output:** `"undefined" "number"` in sloppy mode; `ReferenceError: b is not defined` inside the IIFE in strict mode / ES modules.
* **Explanation:** **Right-to-left assignment grouping and implicit globals.** `var a = b = 5` parses as `var a = (b = 5)`. Only `a` is declared with `var` (staying local to the IIFE). Assigning to undeclared `b` creates a global property in sloppy mode and throws in strict mode.
* **Prevention:** Use ES modules or TypeScript (strict by default) and enable ESLint's `no-multi-assign`.

</details>

---

## 6. `const` in a classic loop

**Input:**

```js
for (const i = 0; i < 3; i++) console.log(i);
```

**Question:** What happens when this loop runs?

<details>
<summary>Show Output &amp; Explanation</summary>

* **Output:** `0`, then `TypeError: Assignment to constant variable.`
* **Explanation:** **Binding immutability on the loop afterthought.** `i` is initialized to `0`, passes `i < 3`, and logs `0`. At the end of the first iteration, `i++` tries to reassign `i`, which `const` forbids.
* **Prevention:** Use `let` for counted loops or prefer `for...of` and array methods; TypeScript also catches this at compile time (`TS2588`).

</details>

---

## 7. `switch` scope

**Input:**

```js
switch (1) {
  case 1: let y = 1; break;
  case 2: let y = 2; break;
}
```

**Question:** Does this run, and if not, when and why does it fail?

<details>
<summary>Show Output &amp; Explanation</summary>

* **Output:** `SyntaxError: Identifier 'y' has already been declared` (thrown during parsing before any line runs).
* **Explanation:** **Single shared lexical block across `case` clauses.** All `case` and `default` labels inside a `switch` share one `{ ... }` block, so two `let y` declarations collide as a redeclaration. Wrapping each case body in its own `{ ... }` fixes it.
* **Prevention:** Enable ESLint's `no-case-declarations`.

</details>

---

## 8. React stale closure

**Input:**

```jsx
const [count, setCount] = useState(0);
const onClick = () => {
  setCount(count + 1);
  setCount(count + 1);
  setTimeout(() => console.log(count), 1000);
};
```

**Question:** On the first click, what does `count` become on the next render, and what logs after 1 second?

<details>
<summary>Show Output &amp; Explanation</summary>

* **Output:** Next render has `count === 1`; console logs `0` after 1 second.
* **Explanation:** **Per-render `const` snapshots and closures.** Each render creates its own immutable `const count` (`0` on the initial render). Calling `setCount(count + 1)` twice queues setting state to `1` twice against that same snapshot, producing `1`. The `setTimeout` callback closes over that same render's `count` (`0`), so switching to `setCount((c) => c + 1)` updates state to `2` but still logs `0` unless you read from a ref (`countRef.current`).
* **Prevention:** Enforce `eslint-plugin-react-hooks` (`exhaustive-deps`), use functional updaters when deriving next state from previous state, and clear timers in `useEffect`.

</details>

---

## 9. `var` vs. `let` in async loop callbacks

**Input:**

```js
for (var i = 0; i < 3; i++) {
  setTimeout(() => console.log("var:", i), 0);
}
for (let j = 0; j < 3; j++) {
  setTimeout(() => console.log("let:", j), 0);
}
```

**Question:** What order and values print once the timers fire?

<details>
<summary>Show Output &amp; Explanation</summary>

* **Output:** `var: 3`, `var: 3`, `var: 3`, then `let: 0`, `let: 1`, `let: 2`.
* **Explanation:** **Shared function binding vs. per-iteration lexical binding.** `var i` creates one binding shared across all passes, which reaches `3` before any timer callback runs. `let j` creates a fresh lexical binding for each iteration, so each callback closes over that pass's value.
* **Prevention:** Enforce `no-var` and `no-loop-func` in ESLint.

</details>

---

## 10. `const` binding immutability vs. object mutation

**Input:**

```js
const user = { role: "eng" };
user.role = "lead";
console.log(user.role);
user = { role: "staff" };
```

**Question:** What logs, and which line throws?

<details>
<summary>Show Output &amp; Explanation</summary>

* **Output:** `"lead"`, then `TypeError: Assignment to constant variable.` on `user = { role: "staff" }`.
* **Explanation:** **Constant reference vs. mutable object.** `const` prevents reassigning the variable's binding to a new reference, not mutating properties inside the referenced object.
* **Prevention:** Use `Object.freeze` for shallow runtime immutability and TypeScript `readonly` / `as const` for compile-time checks.

</details>

---

## 11. Top-level global object attachment

**Input:**

```js
var a = 1;
let b = 2;
const c = 3;
console.log(globalThis.a, globalThis.b, globalThis.c);
```

**Question:** What prints in a classic browser script versus an ES module?

<details>
<summary>Show Output &amp; Explanation</summary>

* **Output:** `1 undefined undefined` in a classic browser script; `undefined undefined undefined` in an ES module.
* **Explanation:** **Global object property creation vs. declarative lexical record.** In a classic script, top-level `var` attaches a property to the global object (`window` / `globalThis`), while `let` and `const` stay in the global declarative environment without creating properties on `globalThis`. In ES modules, top-level `var`, `let`, and `const` are all module-scoped.
* **Prevention:** Ship code as ES modules and avoid relying on globals for shared state.

</details>

---

## 12. `const` inside `for...of`

**Input:**

```js
for (const item of ["a", "b"]) {
  console.log(item);
}
```

**Question:** Why does `const` succeed here when it threw a `TypeError` in question #6?

<details>
<summary>Show Output &amp; Explanation</summary>

* **Output:** `"a"`, then `"b"` (no error).
* **Explanation:** **Fresh per-iteration binding without reassignment.** Unlike a classic `for (const i = 0; i < 3; i++)` loop that tries to mutate one binding via `i++`, `for...of` (and `for...in`) creates a brand-new `const item` binding for every iteration and initializes it once.
* **Prevention:** Prefer `for...of` with `const` whenever you do not need an index counter.

</details>

# 2. HOISTING

> "Hoisting isn't JavaScript physically moving lines upward. Before executing a script, module or function, the engine creates an execution context and sets up its lexical environment in a creation phase. Blocks get their own lexical environment when execution enters them. Every binding in a scope is registered upfront, but each kind of declaration is initialized differently.
>
> Function declarations get their full callable body immediately. `var` is initialized to `undefined`. `let`, `const` and `class` stay uninitialized in the Temporal Dead Zone until execution reaches their line, so early access throws a `ReferenceError`. Function expressions and arrow functions follow the rule of the variable they're assigned to. Imports are hoisted too, and imported modules are evaluated before the importing module's body runs.
>
> In production codebases, I treat hoisting as an engine behavior we understand for debugging, never a pattern we rely on. It usually bites as an unexpected `undefined`, or a TDZ error caused by a circular import. We reduce that risk with ES modules, `const` by default, ESLint's `no-var` and `no-use-before-define`, and circular dependency checks in CI."

```js
sayHi();      // "hi"
console.log(a); // undefined
greet();      // TypeError: greet is not a function

function sayHi() { console.log("hi"); }
var a = 1;
var greet = () => {};
```

# 3. JavaScript `this`

> "For a regular function, `this` depends on **how it's called**, not where it's defined. Arrow functions have no `this` of their own, so they take it from the surrounding scope where they're created."

### Key points

- **Priority:** `new`, then `bind`, then `call`/`apply`, then `obj.method()`, then a plain call.
- **Plain call:** `this` is `undefined` in strict mode, or the global object otherwise.
- **Lost receiver:** passing `obj.method` as a callback drops `obj`. Wrap it in an arrow or bind it.
- **Arrows:** `call`, `apply` and `bind` can't change their `this`, and they can't be used with `new`.
- **Methods:** `call` takes separate arguments, `apply` takes an array, and `bind` returns a new function.

### Lead-level finish

> "In a codebase, I watch for lost `this` in callbacks, event listeners and class methods. I prefer arrows for callbacks and regular method syntax for object methods, and TypeScript's `noImplicitThis` catches many mistakes early."

*Delivery tip: Say the opening and the priority order first (~30 seconds). Add the rest if asked.*

### Whiteboard example (assume strict mode)

```js
const user = {
  name: "Ramya",
  greet() { return this?.name; },
};

// 1. Method call: the object before the dot
user.greet();                  // "Ramya"

// 2. Plain call: the receiver is lost
const greet = user.greet;
greet();                       // undefined

// 3. call / apply: set `this` for one call
greet.call({ name: "Sam" });   // "Sam"
greet.apply({ name: "Ana" });  // "Ana"

// 4. bind: returns a new function with `this` fixed
const bound = greet.bind(user);
bound();                       // "Ramya"

// 5. new: `this` is the new object
function Person(name) { this.name = name; }
new Person("Lee").name;        // "Lee"

// 6. Arrow: takes `this` from the surrounding method
const team = {
  name: "UI",
  members: ["A", "B"],
  list() {
    return this.members.map(m => `${this.name}-${m}`);
  },
};
team.list();                   // ["UI-A", "UI-B"]
```

### How to explain it

> "`greet` is the same function in the first four cases, but the result changes because the call changes. `new` creates a fresh object and uses it as `this`. In `list`, the arrow has no `this` of its own, so it uses `list`'s, which is `team`."

### Real-world bug to mention

```js
setTimeout(user.greet, 0);          // loses `user`
setTimeout(() => user.greet(), 0);  // keeps `user`
```

The first passes only the function. The second calls it as a method, so `this` is `user`.

---

## `Function.prototype.myBind` Polyfill

### Simple implementation

```js
Function.prototype.myBind = function (context, ...args) {
  if (typeof this !== "function") {
    throw new TypeError("myBind must be called on a function");
  }

  const originalFn = this;

  return function (...newArgs) {
    return originalFn.apply(context, [...args, ...newArgs]);
  };
};
```

### Example usage

```js
function greeting(greet) {
  return `${greet} ${this.name}`;
}

const greet1 = greeting.myBind({ name: "Ramya" });
console.log(greet1("Hello")); // "Hello Ramya"
```

### Supporting `new` (when asked as a follow-up)

```js
Function.prototype.myBind = function (context, ...args) {
  if (typeof this !== "function") {
    throw new TypeError("myBind must be called on a function");
  }

  const originalFn = this;

  const boundFn = function (...newArgs) {
    if (this instanceof boundFn) {
      return new originalFn(...args, ...newArgs);
    }
    return originalFn.apply(context, [...args, ...newArgs]);
  };

  return boundFn;
};
```

### Common pitfalls

- Assigning `Function.prototype.myBind() = ...` calls `myBind` while it is still `undefined` and throws a `TypeError`. Assign to `Function.prototype.myBind` without parentheses.
- Binding an arrow function only partially applies arguments (`...args`); its `this` stays locked to its enclosing lexical scope.
- Forgetting `return` inside the target function or inside the returned wrapper causes the call to evaluate to `undefined`.

---

## Quick self-quiz

<details>
<summary>1. Why does <code>const fn = user.greet; fn();</code> return <code>undefined</code> in strict mode?</summary>

Copying `user.greet` into a standalone variable extracts only the function reference and drops `user`. Calling `fn()` is a plain call, so `this` is `undefined` in strict mode.

</details>

<details>
<summary>2. What does <code>arrowFn.bind({ name: "Ramya" })("Hello")</code> change?</summary>

It forwards `"Hello"` as the first argument, while leaving `this` unchanged because arrow functions have no own `this` binding.

</details>

<details>
<summary>3. Why does <code>el.removeEventListener("click", obj.handler.bind(obj))</code> fail to remove the listener?</summary>

Each `.bind(obj)` call returns a brand-new function reference, so it does not match the function identity passed to `addEventListener`. Store the bound function once and reuse it.

</details>

<details>
<summary>4. How does <code>new</code> beat <code>bind</code> in precedence?</summary>

When invoked with `new`, `this` inside the wrapper is an instance of `boundFn` (`this instanceof boundFn`), so the bound `context` is ignored and a fresh instance of `originalFn` is constructed instead.

</details>
