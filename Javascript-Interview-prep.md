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