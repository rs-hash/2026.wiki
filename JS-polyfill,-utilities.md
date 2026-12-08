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