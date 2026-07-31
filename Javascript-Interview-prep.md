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