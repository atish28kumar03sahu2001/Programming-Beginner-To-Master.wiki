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

## Memorization In JavaScript [Click Here]()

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

## Thunk In JavaScript [Click Here]()

In JavaScript, a thunk is a function that wraps an expression to delay its evaluation. Essentially, it's a function that doesn't take any arguments but can be called later to execute some code.

A thunk is a function that returns another function. This can be useful for controlling the execution of a piece of code, especially when dealing with side effects like API calls or complex calculations.

## Tail Recursion In JavaScript [Click Here]()

Tail recursion is a special form of recursion where the recursive call is the last thing executed by the function. In other words, the result of the recursive call is returned directly without any further computation. This allows the JavaScript engine to optimize the recursion by reusing the current stack frame for the next recursive call, effectively turning the recursion into a loop-like structure and avoiding stack overflow errors for large inputs.

Tail recursion is particularly useful in functional programming languages that support tail call optimization (TCO), as it allows for efficient and concise recursive algorithms. However, JavaScript engines do not currently optimize tail calls in the same way, so tail recursion may still lead to stack overflow errors for very large inputs.

