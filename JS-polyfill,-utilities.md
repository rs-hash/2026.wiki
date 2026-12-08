# 1. Debounce

```jsx
const debounce = (fn, wait = 0) => {
  let timeoutId = null;

  return function (...args) {
    clearTimeout(timeoutId);
    timeoutId = setTimeout(() => {
      timeoutId = null;
      fn.apply(this, args);
    }, wait);
  };
};

const testfn = () => console.log("Hello, Test");
const A = debounce(testfn, 5000);

A();
A(); // Cancels the first call; logs "Hello, Test" once after 5 seconds

```
> "When debounce runs, it initializes a timeoutId variable in its lexical scope and returns an inner wrapper function. Because of closures, that returned function maintains access to timeoutId in heap memory across multiple calls.
> Every time the wrapper is invoked, it calls clearTimeout(timeoutId) to cancel any pending timer in the Web APIs, then schedules a new setTimeout for the specified delay. If calls keep coming in before the delay finishes, the timer keeps resetting. Once calls stop for the full duration, the callback finally moves to the Task Queue and invokes the original function using .apply(this, args) so we preserve both the caller's this context and the latest arguments."


<img width="1230" height="1594" alt="image" src="https://github.com/user-attachments/assets/4436797c-8191-4b82-87c0-62f9bef86900" />

# 2. Debounce with flush, cancel

```jsx
/**
 * @param {Function} func
 * @param {number} wait
 * @return {Function}
 */
export default function debounce(func, wait = 0) {
  let timeoutId = null;
  let lastArgs = null;
  let lastThis = null;

  function invoke() {
    // Capture and clear references before calling func
    // to prevent stale state or re-entrancy bugs
    const args = lastArgs;
    const context = lastThis;
    clear();

    if (args) {
      return func.apply(context, args);
    }
  }

  function clear() {
    clearTimeout(timeoutId);
    timeoutId = null;
    lastArgs = null;
    lastThis = null;
  }

  function debounced(...args) {
    lastArgs = args;
    lastThis = this;

    clearTimeout(timeoutId);
    timeoutId = setTimeout(invoke, wait);
  }

  debounced.cancel = function () {
    clear();
  };

  debounced.flush = function () {
    if (timeoutId !== null) {
      return invoke();
    }
  };

  return debounced;
}




```
