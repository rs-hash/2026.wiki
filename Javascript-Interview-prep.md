## 1. What happens internally when JavaScript executes this code? Walk me through the creation phase and execution phase, and explain why the output is what it is.
```js
var x = 10;

function foo() {
    console.log(x);

    var x = 20;

    console.log(x);
}

foo();
```

> 1. When the engine starts, it creates a global execution context.
> 2. During the creation phase, it hoists variable declarations and initializes var to undefined, but leaves let and const uninitialized, in the temporal dead zone. Functions declared with the function keyword are hoisted with their full body. 
> 3. Then, in the execution phase, code runs line by line. 
> 4. So, in this example, when we call foo, a new function execution context is pushed. 
> 5. Inside foo, the local var x is hoisted as undefined. So the first console log prints undefined. 
> 6. Then x is assigned 20, so the next log prints 20. 
> 7. When the function ends, its context pops off the call stack, clean and done.


General answer
> "JavaScript executes code using an Execution Context. Every execution context has two phases: Creation and Execution.

> During the Creation Phase, JavaScript scans the entire code before executing anything. It allocates memory for variables, hoists function declarations by storing the complete function, initializes var variables to undefined, and creates the lexical environment.

> Once the Creation Phase is complete, JavaScript enters the Execution Phase and runs the code line by line. Variables receive their actual values, expressions are evaluated, and whenever a function is called, JavaScript creates a new Function Execution Context that again goes through Creation and Execution phases. After the function completes, its execution context is removed from the call stack, and execution resumes where it left off."

# 2. Closure
> "When a function is created, JavaScript attaches a hidden `[[Environment]]` reference to the lexical environment where that function was defined. When the function is later invoked, the call stack creates a new execution context for it. If the function references variables that aren't local, the engine follows the `[[Environment]]` chain to resolve them. If an outer function has returned but its lexical environment is still referenced by an inner function, the engine keeps that environment alive instead of garbage-collecting it. That retained lexical environment is what we call a closure. The call stack manages execution, while closures rely on lexical environments that outlive the execution context when necessary."

## Closure in react
This is actually one of my favorite interview questions because it separates someone who **knows the definition of closures** from someone who understands **how React works**.

A senior-level answer isn't just "React uses closures." It's **why React relies on them**.

---

# Example 1 — Event Handlers (Most Common)

```jsx
function Counter() {
  const [count, setCount] = React.useState(0);

  function handleClick() {
    console.log(count);
    setCount(count + 1);
  }

  return <button onClick={handleClick}>Increment</button>;
}
```

## Where is the closure?

When this render executes

```js
function Counter() {
```

JavaScript creates a lexical environment.

Inside it lives

```
count = 0
setCount = function
handleClick = function
```

When React reaches

```js
function handleClick() {
    console.log(count);
}
```

JavaScript creates the function object.

That function remembers

```
count
```

through its closure.

Even after the render finishes, `handleClick` still knows which `count` belonged to that render.

---

## Interview Explanation

> Every render creates a new lexical environment. Event handlers close over that render's variables. That's why `handleClick` remembers the value of `count` that existed when it was created.

---

# Example 2 — The Stale Closure Problem

```jsx
function Counter() {
  const [count, setCount] = React.useState(0);

  function handleClick() {
    setTimeout(() => {
      console.log(count);
    }, 3000);
  }

  return (
    <>
      <button onClick={handleClick}>
        Log Later
      </button>

      <button onClick={() => setCount(count + 1)}>
        Increment
      </button>
    </>
  );
}
```

Imagine

```
count = 0

Click Log Later

Immediately click Increment 5 times

count becomes 5
```

Three seconds later...

Output:

```
0
```

People expect

```
5
```

but React prints

```
0
```

Why?

Because the callback didn't capture the **latest state**.

It captured the **state from the render that created it**.

---

## Memory Picture

Render 1

```
Lexical Environment

count = 0

↓

setTimeout callback
        ↑
     Closure
```

Later

```
Render 2

count = 1
```

Later

```
Render 3

count = 5
```

The callback still points here

```
count = 0
```

not here

```
count = 5
```

That's a stale closure.

---

# Why React Works This Way

React does **not** mutate variables.

Each render is like calling

```js
Counter();
```

again.

Every render gets

```
new variables

new functions

new lexical environment
```

So

```
Render 1

count = 0
handleClick1
```

Next render

```
count = 1
handleClick2
```

Next render

```
count = 2
handleClick3
```

Each handler remembers its own render.

---

# Example 3 — Fixing the Stale Closure

Instead of

```js
setCount(count + 1);
```

use

```js
setCount(prev => prev + 1);
```

Now

```jsx
function Counter() {
  const [count, setCount] = React.useState(0);

  function handleClick() {
    setTimeout(() => {
      setCount(prev => prev + 1);
    }, 3000);
  }

  return <button onClick={handleClick}>Increment</button>;
}
```

The updater function doesn't rely on the closed-over `count`. React passes the **latest state** (`prev`) when it executes the update, so it works correctly even after multiple renders.

---

# Example 4 — `useEffect` Depends on Closures

```jsx
function User({ userId }) {
  React.useEffect(() => {
    console.log(userId);
  }, []);

  return null;
}
```

Interview question:

**What gets logged if `userId` changes?**

Answer:

Only the **initial** value.

Why?

The effect callback closed over the lexical environment from the first render.

That is why React's dependency array exists.

Correct version:

```jsx
React.useEffect(() => {
    console.log(userId);
}, [userId]);
```

Now React creates and runs a new effect whenever `userId` changes, so the callback closes over the updated value.

---

# Example 5 — `useCallback`

```jsx
const handleSave = React.useCallback(() => {
    api.save(user.id);
}, [user.id]);
```

Why is `user.id` in the dependency array?

Because the callback closes over `user.id`.

If you omit it,

```jsx
const handleSave = React.useCallback(() => {
    api.save(user.id);
}, []);
```

the callback always remembers the original `user.id`, which can lead to saving the wrong user.

---

# Why Closures Are Essential in React

Without closures:

* Event handlers wouldn't know which state or props to use.
* `useEffect` callbacks couldn't access component values.
* `useCallback` and `useMemo` couldn't remember variables from a render.
* Asynchronous callbacks (`setTimeout`, promises, event listeners) wouldn't retain the context they were created with.

Closures are the mechanism that lets functions carry their surrounding state with them after the render has finished.

---

# How I'd Answer in a Senior Frontend Interview

> React heavily relies on JavaScript closures because every render creates a new lexical environment. Functions like event handlers, effect callbacks, and memoized callbacks automatically close over the variables from the render in which they were created. This is why an event handler can access state without React explicitly passing it around. It's also why stale closure bugs happen—for example, a `setTimeout` callback or a `useEffect` with missing dependencies may capture an outdated value from an earlier render. Understanding closures helps explain React's dependency arrays, functional state updates like `setCount(prev => prev + 1)`, and why hooks behave the way they do. For a senior React developer, closures aren't just a JavaScript concept—they're fundamental to understanding React's rendering model.
