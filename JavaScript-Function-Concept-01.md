## Higher Order Function

In JavaScript, a higher-order function is a function that either takes one or more functions as arguments, returns a function, or both. Higher-order functions are a fundamental concept in functional programming and allow for more flexible and concise code.

[Function As Argument](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/e939fb3a7e460b17172a95ce71b9610959666ee1/JavaScript%20More/func49.js)

[Function That Returns Functions](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/e939fb3a7e460b17172a95ce71b9610959666ee1/JavaScript%20More/func50.js)

[Map, Filter Function](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/e939fb3a7e460b17172a95ce71b9610959666ee1/JavaScript%20More/func50.js)

[Reduce, forEach Function](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/e939fb3a7e460b17172a95ce71b9610959666ee1/JavaScript%20More/func50.js)

## First Order Function [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/2d2e9e9fdb3fe74839254c1ea784bd595fa93a85/JavaScript%20More/func53.js)

A First Order Function is just a normal regular function that does not take any function as one of its parameters and also it does not return another function as its return value inside its body. It is a simple function that accepts the parameters of different data types either primitive or non-primitive and it may or may not return a value as a result of the calculations performed on the passed parameters.

## Variadic Function [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/2d2e9e9fdb3fe74839254c1ea784bd595fa93a85/JavaScript%20More/func54.js)

JavaScript variadic function is a function that can accept any number of arguments. In variadic functions no predefined number of function arguments is present that’s why a function can take any number of arguments. Also, some inbuilt functions in JavaScript are variadic e.g.: min and max functions.

A JavaScript variadic function is a function that can accept any number of arguments. In variadic functions no predefined number of function arguments is present that’s why a function can take any number of arguments. Also, some inbuilt functions in JavaScript are variadic e.g.: min and max functions. There are a few approaches by using these you can create variadic functions in javascript: Using argument object, Using rest parameter.

[Function That Returns A New Function](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/2d2e9e9fdb3fe74839254c1ea784bd595fa93a85/JavaScript%20More/func55.js)

[Function That Manipulates Other Function](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/2d2e9e9fdb3fe74839254c1ea784bd595fa93a85/JavaScript%20More/func56.js)

[Array Methods That Accept Callback Function](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/2d2e9e9fdb3fe74839254c1ea784bd595fa93a85/JavaScript%20More/func57.js)

## Pure Function [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/2d2e9e9fdb3fe74839254c1ea784bd595fa93a85/JavaScript%20More/func58.js)

A pure function is a function that always produces the same output for the same input. Has no side effects. This means it does not alter any external state, such as modifying variables, or object properties, or performing I/O operations (e.g., logging to the console, making HTTP requests).

## Impure Function [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/2d2e9e9fdb3fe74839254c1ea784bd595fa93a85/JavaScript%20More/func59.js)

An impure function is a function that May produce different outputs for the same input due to relying on external states or random values. Has side effects. This means it interacts with or modifies the external state.

1. Determinism: Pure functions are deterministic, meaning the same inputs always result in the same output. Impure functions are non-deterministic.

2. Side Effects: Pure functions have no side effects and do not alter any external state. Impure functions have side effects and can modify external states.

## Currying In JavaScript [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/2d2e9e9fdb3fe74839254c1ea784bd595fa93a85/JavaScript%20More/func60.js)

Currying is a functional programming technique in JavaScript where a function is transformed into a series of functions, each taking a single argument. This transformation allows for the creation of more specialized and reusable functions.

In a curried function, instead of taking all arguments at once, the function takes the first argument and returns a new function that takes the second argument, and so on, until all arguments have been provided. This results in a sequence of functions, each accepting a single argument.

### Benefits Of Currying

1. Reusability: Curried functions allow for the creation of more specific functions from a general function by fixing some arguments. This can lead to higher reusability and cleaner code.

2. Function Composition: Currying makes it easier to compose functions. Functions can be created and combined incrementally, leading to more flexible and modular code.

3. Partial Application: Currying enables partial application, where a function can be called with fewer arguments than it expects, returning a new function that takes the remaining arguments.

## Memorization In JavaScript [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/2ed466ac879b059ef91f1f3226f09dee6fa58eb9/JavaScript%20More/func61.js)

In JavaScript, memoization is a programming technique used to improve the performance of functions by caching their previously computed results. When a memoized function is called with the same arguments, the cached result is returned instead of recomputing the result. 

This can significantly speed up functions that are computationally expensive and called frequently with the same arguments. Memoization involves storing the results of function calls and returning the cached result when the same inputs occur again.

### Benefits Of Memorization

1. Performance Improvement: By caching results, memoization reduces the need for redundant calculations, leading to faster execution times for repeated function calls with the same arguments.

2. Efficiency in Recursive Functions: Memoization is particularly useful in optimizing recursive functions like those used in dynamic programming (e.g., Fibonacci, factorial, etc.).

3. Simple Implementation: Memoization can be easily implemented and applied to existing functions without significant changes to their logic.

### Use Cases Of Memorization

1. Dynamic Programming Problems: Problems that can be broken down into overlapping subproblems, such as computing Fibonacci numbers, the knapsack problem, and more.

2. Expensive Calculations: Functions that perform expensive calculations (e.g., complex mathematical operations, data fetching) and are called multiple times with the same inputs.

3. Improving Web Performance: Enhancing the performance of web applications by caching the results of computationally intensive operations.

## Thunk In JavaScript [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/2ed466ac879b059ef91f1f3226f09dee6fa58eb9/JavaScript%20More/func62.js)

In JavaScript, a thunk is a function that wraps an expression to delay its evaluation. Essentially, it's a function that doesn't take any arguments but can be called later to execute some code.

A thunk is a function that returns another function. This can be useful for controlling the execution of a piece of code, especially when dealing with side effects like API calls or complex calculations.

## Tail Recursion In JavaScript [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/2ed466ac879b059ef91f1f3226f09dee6fa58eb9/JavaScript%20More/func63.js)

Tail recursion is a special form of recursion where the recursive call is the last thing executed by the function. In other words, the result of the recursive call is returned directly without any further computation. This allows the JavaScript engine to optimize the recursion by reusing the current stack frame for the next recursive call, effectively turning the recursion into a loop-like structure and avoiding stack overflow errors for large inputs.

Tail recursion is particularly useful in functional programming languages that support tail call optimization (TCO), as it allows for efficient and concise recursive algorithms. However, JavaScript engines do not currently optimize tail calls similarly, so tail recursion may still lead to stack overflow errors for very large inputs.

## Synchronous & Asynchronous Programming In JavaScript

### Synchronous Programming [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/2ed466ac879b059ef91f1f3226f09dee6fa58eb9/JavaScript%20More/func64.js)

Synchronous code is executed in the order that it is written. When a statement in synchronous code is executed, the program will wait for that statement to finish before executing the next statement. This can cause the program to become unresponsive if a statement takes a long time to implement.

In synchronous programming, code is executed sequentially, one statement at a time. Each statement waits for the previous one to finish before executing. This means that if a function takes a long time to complete, it will block the execution of other code.

Synchronous programming executes tasks sequentially. Each task must complete before the next one begins. Blocking: The next line of code cannot execute until the current one has finished. Simple to Understand: The flow of execution is straightforward, similar to reading a book. Predictable Execution Order: Tasks are executed in the order they appear in the code.

### Asynchronous Programming [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/2ed466ac879b059ef91f1f3226f09dee6fa58eb9/JavaScript%20More/func65.js)

Asynchronous programming allows multiple operations to be performed concurrently. Instead of waiting for a function to complete before moving on to the next statement, asynchronous functions return immediately, and the rest of the code continues to execute. When the asynchronous operation completes, a callback function handles the result.

Asynchronous programming is commonly used in JavaScript for tasks like fetching data from a server, handling user input, and performing animations, where it's important to keep the user interface responsive. Promises and async/await are modern JavaScript features that make asynchronous code easier to read and write.

Asynchronous programming allows tasks to run concurrently. A task can be initiated and the program can move on to other tasks before the initial one completes. Non-blocking: Tasks can run concurrently, enabling the program to perform other operations while waiting for certain tasks to complete. Complex Control Flow: Requires managing callbacks, promises, or async/await to handle the flow of execution. Unpredictable Execution Order: Tasks may complete out of order, depending on how long each task takes.

## What Is Difference Between Function Declaration & Function Expression In JavaScript

### Function Declaration [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/2ed466ac879b059ef91f1f3226f09dee6fa58eb9/JavaScript%20More/func66.js)

Defined using the function keyword followed by the function name and parameters. Can be called before it's declared (due to hoisting).

### Function Expression [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/2ed466ac879b059ef91f1f3226f09dee6fa58eb9/JavaScript%20More/func67.js)

Defined by assigning a function to a variable or constant. Cannot be called before it's defined (not hoisted).

## Function Hoisting [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/1d0cd93fd501d539eb469d4d2000110dbcc8d6f4/JavaScript%20More/func68.js)

Function declarations are hoisted, meaning they are "moved" to the top of their containing scope during the compilation phase, so they can be called before they are declared in the code. Function expressions are not hoisted, so they cannot be called before they are defined.

Anonymous Functions: Function expressions can be anonymous (i.e., without a name), whereas function declarations must have a name.

### Syntax [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/1d0cd93fd501d539eb469d4d2000110dbcc8d6f4/JavaScript%20More/func69.js)

Function declarations use the function keyword followed by the function name and parameters. Function expressions define a function as part of an assignment or expression, such as assigning a function to a variable.

### Usage [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/1d0cd93fd501d539eb469d4d2000110dbcc8d6f4/JavaScript%20More/func70.js)

Function declarations are often used for defining named functions that need to be accessible throughout the code. Function expressions are commonly used for creating functions on the fly, as arguments to other functions, or for defining functions within a block of code.

## First Class Function

In JavaScript, functions are first-class citizens, which means they can be treated like any other value. This allows you to assign functions to variables, pass them as arguments to other functions, return them from other functions, and store them in data structures. Here's a brief overview of how you can use functions as first-class citizens in JavaScript. This flexibility allows for powerful functional programming paradigms in JavaScript.

[Assigning Functions To Variable](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/bbd596d271622bdf0d48b61932d1c19438bc60dc/JavaScript%20More/func71.js)

[Returning Functions From Other Functions](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/bbd596d271622bdf0d48b61932d1c19438bc60dc/JavaScript%20More/func72.js)

[Passing Functions As Arguments To Other Functions](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/bbd596d271622bdf0d48b61932d1c19438bc60dc/JavaScript%20More/func73.js)

[Storing Functions In DataStructure](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/bbd596d271622bdf0d48b61932d1c19438bc60dc/JavaScript%20More/func74.js)

## Generator Function [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/bbd596d271622bdf0d48b61932d1c19438bc60dc/JavaScript%20More/func75.js)

Generator functions in JavaScript are a special type of function that can be paused and resumed, allowing you to control the flow of execution more precisely. They are defined using the function* syntax and use the yield keyword to pause execution. A generator function is a function that can yield multiple values one at a time, pausing its execution and resuming later from where it left off. It returns a generator object, which is an iterator. 

### Features Of Generator Function [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/bbd596d271622bdf0d48b61932d1c19438bc60dc/JavaScript%20More/func76.js)

1. Defined with function*: A generator function is defined using the function* syntax.

2. Yield Keyword: Use the yield keyword to pause the function's execution and return a value.

3. Iterator Interface: Returns a generator object that implements the iterator interface.

4. State Persistence: Maintains state between yield calls, allowing it to resume execution with the same state.

5. Multiple Yields: Can yield multiple values throughout its execution.

6. Asynchronous Generators: With async and await, generator functions can handle asynchronous operations.

Generator functions allow for pausing and resuming execution using the yield keyword.

1. State Persistence: They maintain state between yield calls.

2. Multiple Yields: Can yield multiple values over time.

3. Iterator Protocol: Return generator objects that conform to the iterator protocol.

Asynchronous Generators: Can handle asynchronous operations using async and await.
Generator functions provide a powerful way to handle sequences of values and asynchronous operations in JavaScript, making them useful for tasks like iterating over large datasets, implementing lazy evaluation, and managing asynchronous flows.

## Recursive Function [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/bbd596d271622bdf0d48b61932d1c19438bc60dc/JavaScript%20More/func77.js)

Recursive functions in JavaScript are functions that call themselves until a certain condition is met, often used for tasks that can be divided into similar subtasks. A recursive function is a function that calls itself to solve a problem. It typically has a base case to stop the recursion and a recursive case that reduces the problem size at each step.

### Features Of Recursive Function [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/bbd596d271622bdf0d48b61932d1c19438bc60dc/JavaScript%20More/func78.js)

1. Base Case: The condition that stops the recursion.

2. Recursive Case: The part of the function that calls itself with a reduced problem size.

3. Stack Overflow Risk: Too many recursive calls can lead to a stack overflow error.

4. Elegant Solutions: Often provide a clean and elegant way to solve problems that have repetitive subproblems.

## Errors & Types Of Errors

1. Syntax Error: This occurs when there is a mistake in the syntax of the code.

2. Reference Error: This Occurs when a variable that is not declared is referenced.

3. TypeError: Occurs when a value is not of the expected type.

4. RangeError: Occurs when a value is not within the set or range of allowable values.

```javascript
//SyntaxError
console.log("Hello World!";

//ReferenceError
console.log(nonExistVar);

//TypeError
let num = 123;
num.toUpperCase();

//RangeError
function createArray(size) {
    return new Array(size);
}
createArray(-1);
```
5. EvalError: Occurs when the eval() function is used incorrectly (though it's rarely encountered in modern JavaScript).

6. URIError: This occurs when there is an error in encoding or decoding the URI.

7. InternalError: This occurs when an internal JavaScript engine error is thrown. This is rare and usually related to stack overflows or excessive recursion.

8. AggregateError: Represents multiple errors wrapped in a single error when multiple operations fail.

```javascript
//EvalError
try {
    throw new EvalError("This is an EvalError example");
} catch (e) {
    console.log(e.name + ': ' + e.message);
}

//URIError
decodeURIComponent('%');

//InternalError
function recursive(){
    return recursive();
}
recursive();

//AggregateError
try{
    throw new AggregateError([
        new Error("Error1"),
        new Error("Error2")
    ],"Multiple Errors Occured")
} catch(e){
    console.log(e.message);
    e.errors.forEach(err => console.log(err.message));
}
```

## Function Method, Static Method & Instance Method

## Function Method [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/597cdcbeb6cb6b5fc02d292fc4d90ac86c7c39eb/JavaScript%20More/func79.js)

Function Methods are methods available on JavaScript function objects that allow manipulation of the function’s context and arguments.  Bind Creates a new function that, when called, has this keyword set to the provided value. call: Calls a function with a given value and arguments provided individually. Apply Calls a function with a given value and arguments provided as an array.

### Static Method [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/597cdcbeb6cb6b5fc02d292fc4d90ac86c7c39eb/JavaScript%20More/func80.js)

Static methods are methods defined on a class itself, rather than on instances of the class. They are called on the class directly. Defined with static keyword. Cannot access instance properties. Used for utility functions related to the class.

### Instance Method [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/597cdcbeb6cb6b5fc02d292fc4d90ac86c7c39eb/JavaScript%20More/func81.js)

Instance methods are methods defined on the instances of a class. They are called on instantiated objects. Defined without static keyword. Can access instance properties via this. Used for operations on specific instances of the class.

## Difference Between Apply, Bind & Call

### Apply [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/597cdcbeb6cb6b5fc02d292fc4d90ac86c7c39eb/JavaScript%20More/func82.js)

The apply method calls a function with a given value, and arguments are provided as an array (or an array-like object). Allows you to pass arguments as an array. Useful for passing arrays of arguments to functions that expect individual arguments.

### Bind [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/597cdcbeb6cb6b5fc02d292fc4d90ac86c7c39eb/JavaScript%20More/func83.js)

The bind method creates a new function that, when called, has this keyword set to the provided value, with a given sequence of arguments preceding any provided when the new function is called. Returns a new function with this bound to the provided context. Useful for creating functions with a preset context that can be called later. Partially applies arguments.

### Call [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/597cdcbeb6cb6b5fc02d292fc4d90ac86c7c39eb/JavaScript%20More/func84.js)

The call method calls a function with a given value, and arguments are provided individually. Allows you to pass arguments one by one. Useful for calling functions with a specific context and individual arguments.

## Event Loop In JavaScript

The event loop in JavaScript is a fundamental concept that allows for asynchronous programming by handling the execution of multiple operations concurrently without blocking the main thread. It is responsible for executing callbacks and ensuring smooth performance of the JavaScript runtime, especially in environments like the browser or Node.js.

```javascript
console.log('Start');

setTimeout(() => {
  console.log('Timeout callback');
}, 1000);

console.log('End');
```

### How The Event Loop Works

1. Call Stack: The call stack is a data structure that keeps track of function calls. When a function is called, it's added to the call stack, and when it returns, it's removed from the call stack.

2. Web APIs: In the browser environment, Web APIs provide features such as DOM manipulation, setTimeout, HTTP requests, etc. When asynchronous operations are invoked, they are handled by Web APIs.

3. Callback Queue: Once an asynchronous operation completes, its callback is pushed to the callback queue.

4. Event Loop: The event loop continuously checks the call stack to see if it's empty. If the call stack is empty, it pushes the first callback from the callback queue to the call stack.

```javascript
console.log('Start');

setTimeout(() => {
  console.log('Timeout callback');
}, 0);

Promise.resolve().then(() => {
  console.log('Promise callback');
});

console.log('End');
```

The event loop is a crucial mechanism for handling asynchronous operations in JavaScript, allowing for non-blocking code execution and efficient handling of I/O operations, timers, and more. Understanding the event loop helps in writing better asynchronous code and debugging complex JavaScript applications.