## Function

A JavaScript function is a block of code designed to perform a particular task. A JavaScript function is executed when "something" invokes it (calls it). A JavaScript function is defined with the function keyword, followed by a name and parentheses ().
 
Function names can contain letters, digits, underscores, and dollar signs (same rules as variables). The parentheses may include parameter names separated by commas: (parameter1, parameter2, ...) The code to be executed, by the function, is placed inside curly brackets: {}
 
Function parameters are listed inside the parentheses () in the function definition. Function arguments are the values received by the function when it is invoked. Inside the function, the arguments (the parameters) behave as local variables.

### Function Invocation

The code inside the function will execute when "something" invokes (calls) the function: When an event occurs (when a user clicks a button) When it is invoked (called) from JavaScript code Automatically (self-invoked).

### Function Return

When JavaScript reaches a return statement, the function will stop executing. If the function was invoked from a statement, JavaScript will "return" to execute the code after the invoking statement. Functions often compute a return value. The return value is "returned" back to the "caller":

### Local Variable & Global Variable [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/c39df1797a1b7f111fc439ff9d7f4973084b0051/JavaScript%20More/func1.js) [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/c39df1797a1b7f111fc439ff9d7f4973084b0051/JavaScript%20More/func2.js)

Variables declared within a JavaScript function, become LOCAL to the function. Local variables can only be accessed from within the function. Since local variables are only recognized inside their functions, variables with the same name can be used in different functions. 

Local variables are created when a function starts and deleted when the function is completed. A JavaScript global variable is declared outside the function or declared with a window object. It can be accessed from any function.

### JavaScript Variable

In JavaScript, objects and functions are also variables. Scope determines the accessibility of variables, objects, and functions from different parts of the code.

### Automatically Global

If you assign a value to a variable that has not been declared, it will automatically become a GLOBAL variable. This code example will declare a global variable carName, even if the value is assigned inside a function.

### Strict Mode

All modern browsers support running JavaScript in "Strict Mode". You will learn more about how to use strict mode in a later chapter of this tutorial. In "Strict Mode", undeclared variables are not automatically global.

### Lifetime of JavaScript Variable

The lifetime of a JavaScript variable starts when it is declared. Function (local) variables are deleted when the function is completed. In a web browser, global variables are deleted when you close the browser window (or tab). Function arguments (parameters) work as local variables inside functions.

## Lexical Scope, Global Scope, Function Scope, Block Scope, Local Scope, Script Scope, Module Scope

### Lexical Scope [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/c39df1797a1b7f111fc439ff9d7f4973084b0051/JavaScript%20More/func3.js)

Lexical scope in JavaScript means the scope of a variable is determined by its position in the source code. A function captures its lexical scope, accessing variables from its scope and any outer scopes. This ensures predictable variable resolution based on the code structure rather than the call stack at runtime.

### Global Scope [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/c39df1797a1b7f111fc439ff9d7f4973084b0051/JavaScript%20More/func4.js)

Variables declared outside of any function or block have a global scope. They can be accessed from anywhere in the code, including within functions or blocks. A variable declared outside a function becomes GLOBAL. A global variable has a Global Scope: All scripts and functions on a web page can access it. 

Variables declared Globally (outside any function) have Global Scope. Global variables can be accessed from anywhere in a JavaScript program. Variables declared with var, let and const are quite similar when declared outside a block. They all have a Global Scope.

### Function Scope [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/c39df1797a1b7f111fc439ff9d7f4973084b0051/JavaScript%20More/func5.js)

Variables declared inside a function have a scope limited to that function. They cannot be accessed from outside the function.  A variable declared outside a function becomes GLOBAL. A global variable has a Global Scope: All scripts and functions on a web page can access it. 

Variables declared Globally (outside any function) have Global Scope. Global variables can be accessed from anywhere in a JavaScript program. Variables declared with var, let and const are quite similar when declared outside a block. They all have a Global Scope.

### Block Scope [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/c39df1797a1b7f111fc439ff9d7f4973084b0051/JavaScript%20More/func6.js)

With the introduction of ES6, the let and const keywords allow variables to be block-scoped. Variables declared using let or const are limited to the block (enclosed by curly braces) in which they are defined. Before ES6 (2015), JavaScript had only Global and Function scopes. 
ES6 introduced two important new JavaScript keywords: let and const. These two keywords provide Block Scope in JavaScript. Variables declared inside a { } block cannot be accessed from outside the block: Variables declared with the var keyword can NOT have block scope. Variables declared inside a { } block can be accessed from outside the block.

### Local Scope [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/c39df1797a1b7f111fc439ff9d7f4973084b0051/JavaScript%20More/func7.js)

Local scope in JavaScript refers to the scope that is created within a function. Variables declared within a function are local to that function and cannot be accessed from outside the function. These variables are said to have "function scope."

Local scope is the context within which a variable is accessible, defined by the boundaries of a function. Variables declared with var, let, or const inside a function are confined to that function and are not visible or accessible from outside the function. 

Variables declared within a JavaScript function, become LOCAL to the function. Local variables have Function Scope: They can only be accessed from within the function. Since local variables are only recognized inside their functions, variables with the same name can be used in different functions. Local variables are created when a function starts and deleted when the function is completed.

### Script Scope

Script scope is utilized when variables are declared using `let` and `const` in one file but are accessed and manipulated in another file. This scenario exemplifies the concept of script scope.

### Module Scope

Module scope refers to the scope within a JavaScript module. When using the module system (e.g., ES6 modules with import and export), each module has its scope. Variables and functions declared in one module are not accessible in another module unless they are explicitly exported and imported.

```javascript
// module1.js
const moduleScopedVar = "I'm a module scoped variable";

export function getModuleScopedVar() {
  return moduleScopedVar;
}

// module2.js
import { getModuleScopedVar } from './module1.js';

console.log(getModuleScopedVar()); // "I'm a module scoped variable"
console.log(moduleScopedVar); // Error: moduleScopedVar is not defined
```

## Difference Between this.a & window.a

### Scope [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/9c0720106f926cfe04b1ae77cf673dc192182151/JavaScript%20More/func8.js)

`this.variable_name` typically refers to a variable within the context of an object or a function, depending on the current execution context. `window.variable_name` refers to a variable in the global scope and is attached to the `window` object in a browser environment.

### Context [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/9c0720106f926cfe04b1ae77cf673dc192182151/JavaScript%20More/func9.js)

`this.variable_name` is context-dependent and can change based on the context in which it is used. It often refers to an object or instance. `window.variable_name` is always in the global context and refers to a global variable.

### Implicit Object Binding [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/9c0720106f926cfe04b1ae77cf673dc192182151/JavaScript%20More/func10.js)

`this.variable_name` is often used with object methods to access properties and values within the object. It's bound to the object the method is called on. `window.variable_name` is a direct reference to a global variable in the browser's global object.

### Function Execution [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/9c0720106f926cfe04b1ae77cf673dc192182151/JavaScript%20More/func11.js)

Within a function, `this.variable_name` refers to a variable within the object or instance the function was called on. `window.variable_name` is available globally within the function but might not necessarily be defined there.

### Variable Declaration [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/9c0720106f926cfe04b1ae77cf673dc192182151/JavaScript%20More/func12.js)

`this.variable_name` assumes that `variable_name` is already declared as a property of the object or function's context. `window.variable_name` directly accesses a global variable, and it doesn't need to be declared with `var`, `let`, or `const`.

### Global Namespace [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/9c0720106f926cfe04b1ae77cf673dc192182151/JavaScript%20More/func13.js)

`this.variable_name` doesn't add variables to the global namespace; they are limited to the object's scope or function's context. `window.variable_name` adds variables to the global namespace, which can lead to naming conflicts and pollution.

### Use In Function [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/9c0720106f926cfe04b1ae77cf673dc192182151/JavaScript%20More/func14.js)

`this.variable_name` is often used within object methods to access or modify properties of the object. `window.variable_name` can be accessed and modified within functions but is generally avoided to prevent global namespace pollution.

### Strict Mode [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/9c0720106f926cfe04b1ae77cf673dc192182151/JavaScript%20More/func15.js)

In strict mode, using `this.variable_name` without a defined object context may result in an error. `window.variable_name` is still accessible in strict mode, but it's considered good practice to avoid it.

### Dynamic Binding [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/9c0720106f926cfe04b1ae77cf673dc192182151/JavaScript%20More/func16.js)

The value of `this.variable_name` can change dynamically depending on how a function is called, making it useful for methods in object-oriented programming. `window.variable_name` remains a constant reference to the global scope and doesn't change based on function calls.

### Global Object [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/9c0720106f926cfe04b1ae77cf673dc192182151/JavaScript%20More/func17.js)

`This` within a global context, outside of any function or object, usually refers to the `window` object in a browser environment. `window.variable_name` is a direct reference to a property of the `window` object.

## Difference Between this & window

### scope [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/8f94f1c43298693b5925a536c65210313ff0b2df/JavaScript%20More/func18.js)

`this`: The value of `this` depends on the context in which it's used. It can vary within different parts of your code, like inside functions, object methods, or event handlers. It usually refers to the object that is currently executing the code.

`window`: The `window` object is the global object in a web browser's environment. It's always accessible globally and contains properties and methods related to the browser's window, such as the `document`, `location`, and `console` objects.

### Context [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/8f94f1c43298693b5925a536c65210313ff0b2df/JavaScript%20More/func19.js)

`this`: The value of `this` is dynamic and depends on how a function or method is called. It is often used to access or modify properties of the object or context in which it's invoked.

`window`: `window` is a fixed reference to the global object. It represents the worldwide context of a browser and doesn't change based on function calls or object methods.

### Object Association [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/8f94f1c43298693b5925a536c65210313ff0b2df/JavaScript%20More/func20.js)

`this`: It is often used within methods of objects to access properties and values of that object. In this context, `this` refers to the object itself. `window`: `window` is not associated with an object but is a top-level object containing all global variables and functions.

### Global Object [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/8f94f1c43298693b5925a536c65210313ff0b2df/JavaScript%20More/func21.js)

`this`: In the global context (outside of any function or object), `this` typically refers to the `window` object in a browser environment. `window` is always a reference to the global object.

### Use In Function [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/8f94f1c43298693b5925a536c65210313ff0b2df/JavaScript%20More/func22.js)

`this`: Used within functions and object methods to access the context in which the function is executed. It can be beneficial in object-oriented programming for method chaining. 

`window`: Can be accessed and modified within functions, but it's not a recommended practice to modify global variables directly to avoid naming conflicts and pollution of the global namespace.

### Strict Mode [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/8f94f1c43298693b5925a536c65210313ff0b2df/JavaScript%20More/func23.js)

In strict mode, `this` behaves differently and is often `undefined` in the global context. This is to prevent potential issues and encourage better coding practices. `window` is still accessible in strict mode.

## Fat Arrow Function [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/a165f1771a6104ca19f3815a3adce6f755b23c4a/JavaScript%20More/func24.js)

An arrow function in JavaScript is a concise way to write anonymous functions, also known as lambda functions or fat arrow functions. They were introduced in ECMAScript 6 (ES6) and provide a more concise syntax compared to traditional function expressions. Arrow functions are often used for defining small, single-expression functions.

1. Parameters: These are the input values that the function takes. You can have zero or more parameters. If there are no parameters, you need to include empty parentheses.

2. Arrow(=>): The arrow => separates the parameter list from the function body.

3. Expression: This is the code that gets executed when the arrow function is called. The result of this expression is implicitly returned from the function, which means you don't need to use the return keyword for single expressions.

### Characteristics

They do not have their binding. Instead, they inherit this value from the enclosing lexical context (usually the surrounding function or the global context). They cannot be used as constructor functions to create objects. They cannot have their own arguments object. 

They inherit the arguments from the containing function. Arrow functions are beneficial for short and simple functions and are commonly used in modern JavaScript code for their concise syntax and the way they handle this keyword, making it easier to manage context in certain situations.

## Difference Between Function & Arrow Function

1. This Binding [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/a165f1771a6104ca19f3815a3adce6f755b23c4a/JavaScript%20More/func25.js)
   * Function Declaration: Binds its own this value, which can vary depending on how the function is called (e.g., with new, call, apply, or bind).
   * Arrow Function: Lexically captures the this value of the surrounding context (the context in which the arrow function is defined), which means it does not have its own this binding.

2. Argument Object [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/a165f1771a6104ca19f3815a3adce6f755b23c4a/JavaScript%20More/func26.js)
   * Function Declaration: Has access to the arguments object, which contains all the arguments passed to the function.
   * Arrow Function: Does not have its own arguments object. Instead, you can use the rest parameter syntax (...args) to gather arguments into an array.

3. Constructor Use [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/a165f1771a6104ca19f3815a3adce6f755b23c4a/JavaScript%20More/func27.js)
   * Function Declaration: Can be used as a constructor function with the new keyword to create new objects.
   * Arrow Function: Cannot be used as a constructor. Attempting to use an arrow function with new will result in a runtime error.

4. Use Of Arguments [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/a165f1771a6104ca19f3815a3adce6f755b23c4a/JavaScript%20More/func28.js)
   * Function Declaration: Can use the arguments object to access all arguments passed to the function, even if they were not declared in the function signature.
   * Arrow Function: Does not have its own arguments object. If you need to access all arguments passed to an arrow function, you can use the rest parameter syntax (...args).

5. New.target [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/a165f1771a6104ca19f3815a3adce6f755b23c4a/JavaScript%20More/func29.js)
   * Function Declaration: Can use the arguments object to access all arguments passed to the function, even if they were not declared in the function signature.
   * Arrow Function: Does not have its own arguments object. If you need to access all arguments passed to an arrow function, you can use the rest parameter syntax (...args).

**_In general, arrow functions are more concise and lexically scoped, making them suitable for many use cases, especially for simple functions and callbacks. However, function declarations offer more flexibility and are necessary in certain situations, such as when you need access to the arguments object or when you want to define a constructor function._**

## Callback Function [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/80450983cdb12f807beea31708654484c77f29f4/JavaScript%20More/func30.js)

A callback is a function passed as an argument to another function. This technique allows a function to call another function. A callback function can run after another function has finished. 

A callback function is a concept in programming where a function is passed as an argument to another function and is executed at a later time or under certain conditions.  

Callback functions are used in various programming languages, but they are particularly prevalent in JavaScript due to its asynchronous nature.  In JavaScript, a callback function is a function that is passed as an argument to another function and is executed after some operation has been completed. 
 
Callback functions are commonly used in asynchronous programming, where a function needs to wait for an operation (such as data retrieval, file reading, or network requests) to complete before continuing its execution.

Callback functions are essential in JavaScript for handling asynchronous operations like fetching data, event handling, and more. They allow you to write non-blocking code and manage asynchronous flows effectively.

### Callback Hell [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/80450983cdb12f807beea31708654484c77f29f4/JavaScript%20More/func31.js) [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/80450983cdb12f807beea31708654484c77f29f4/JavaScript%20More/func32.js)

Callback hell, also known as the "Pyramid of Doom," refers to the situation that arises in asynchronous JavaScript programming when callbacks are nested within callbacks within callbacks, making the code difficult to read, understand, and maintain. This can happen when dealing with multiple asynchronous operations or when handling error conditions.

### Passing Function As Argument [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/80450983cdb12f807beea31708654484c77f29f4/JavaScript%20More/func33.js)

In many programming languages, functions are treated as first-class citizens, which means they can be assigned to variables, passed as arguments to other functions, and returned from functions just like any other data type. Callback functions take advantage of this feature by allowing you to pass a function as an argument to another function.

## Executing Timing

Callback functions can be executed at different times, depending on the context in which they are used. They can be, `Synchronous Callback` & `Asynchronous Callback`.

### Synchronous Callback [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/d0a4e1dea8188b7245f49efb562099ebece28516/JavaScript%20More/func34.js)

A synchronous callback is a callback that is executed immediately after the completion of the function it is passed to. The function waits for the callback to finish before continuing its execution.

These are executed immediately within the same call stack as the function that uses them. They don't involve asynchronous operations and are typically used for simple operations.

### Asynchronous Callback [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/d0a4e1dea8188b7245f49efb562099ebece28516/JavaScript%20More/func35.js)

An asynchronous callback is a callback that is not executed immediately after the completion of the function it is passed to. Instead, it is queued to be executed at a later point in time. These are executed later, typically after an asynchronous operation like reading a file or making an API request has been completed. Asynchronous callbacks are essential for non-blocking code execution. 

we have an example of both synchronous and asynchronous callback functions. The synchronous forEach method of an array uses a callback function, while the asynchronous setTimeout function uses a callback for delayed execution.

## Anonymous Function [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/d0a4e1dea8188b7245f49efb562099ebece28516/JavaScript%20More/func36.js)

It is a function that does not have any name associated with it. Normally we use the function keyword before the function name to define a function in JavaScript, however, in anonymous functions, we use only the function keyword without the function name. 

An anonymous function is not accessible after its initial creation, it can only be accessed by a variable it is stored in as a function as a value. An anonymous function can also have multiple arguments, but only one expression.

## Self-Executing Function / Immediate Invoked Function [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/d0a4e1dea8188b7245f49efb562099ebece28516/JavaScript%20More/func37.js)

The self-executing anonymous function is a special function that is invoked right after it is defined. There is no need to call this function anywhere in the script. This type of function has no name and hence it is called an anonymous function. The function has a trailing set of parentheses. The parameters for this function could be passed in the parenthesis.

**_Task Queue Javascript can do only one thing at a time. The rest are queued to the task queue waiting to be executed. When we run settimeout, web APIs will run a timer and push the function provided to settimeout to the task queue once the timer ends. These tasks will be pushed to the stack where they can executed._**

## SetTimeout Function [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/d0a4e1dea8188b7245f49efb562099ebece28516/JavaScript%20More/func38.js)

setTimeout is a function in JavaScript used to delay the execution of a function or a piece of code. It takes two arguments: the first argument is the function or code to be executed, and the second argument is the time (in milliseconds) to wait before executing the code. It returns a unique identifier (ID) for the timeout that can be used to cancel the timeout using clearTimeout.

## setInterval Function [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/d0a4e1dea8188b7245f49efb562099ebece28516/JavaScript%20More/func39.js)

setInterval is a function in JavaScript used to repeatedly execute a function or a piece of code at specified intervals. It takes two arguments: the first argument is the function or code to be executed, and the second argument is the interval (in milliseconds) at which the code should be executed. It returns a unique identifier (ID) for the interval that can be used to cancel the interval using clearInterval.

## clearTimeout Function [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/d0a4e1dea8188b7245f49efb562099ebece28516/JavaScript%20More/func40.js)

clearTimeout is a function used to cancel a timeout set by setTimeout. It takes the unique identifier (ID) returned by setTimeout as its argument.

## clearInterval Function [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/d0a4e1dea8188b7245f49efb562099ebece28516/JavaScript%20More/func41.js)

In JavaScript, clearInterval is a function used to cancel a recurring action that was set up using setInterval. It takes the interval ID returned by setInterval as its argument. Once clearInterval is called with this ID, the recurring action will stop.

## Closure In JavaScript [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/22e09c6c8b65005d065caa4e92e252e787f5c3e9/JavaScript%20More/func42.js)

In JavaScript, closure is a fundamental and powerful concept. It occurs when a function "closes over" its surrounding lexical scope, retaining access to the variables, parameters, and functions within that scope even after the outer function has finished executing. Closures are essential for maintaining data encapsulation, creating private variables, and enabling more flexible and modular code.

Closures are a fundamental concept in JavaScript that allows a function to access variables from an enclosing scope, even after the outer function has finished executing. Here's a detailed explanation of closures in JavaScript

### What Is Closure

A closure is a combination of a function and the lexical environment within which that function was declared. It gives you access to an outer function's scope from an inner function.

### How Closure Work

When a function is created, it captures its lexical environment, which consists of all the variables that were in scope at the time the function was created. This environment is retained, allowing the function to access those variables even when it is executed outside their original scope.

### Key Points

1. A closure retains access to its outer scope even after the outer function has finished executing.

2. Closures can lead to memory leaks if not managed properly, especially in long-running applications.

3. They are a powerful feature of JavaScript, enabling encapsulation and data privacy.

## JavaScript Garbage

Garbage collection is a critical process in computer programming, particularly in memory management. It functions as an automated cleanup crew for a program, responsible for identifying and reclaiming memory that is no longer in use or referenced. Imagine a room where you keep adding items. 

Over time, some items become unnecessary or forgotten, cluttering the room. Garbage collection is like a system that periodically checks the room, identifies unneeded items, and clears them out, making space for new items and ensuring efficient memory usage. 

In programming, it helps prevent memory leaks and ensures the program does not use more memory than necessary, improving overall performance and stability. Garbage collection is necessary to prevent eventual memory exhaustion, release memory from out-of-scope variables, and avoid memory leaks.

[Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/22e09c6c8b65005d065caa4e92e252e787f5c3e9/JavaScript%20More/func43.js) 

[Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/22e09c6c8b65005d065caa4e92e252e787f5c3e9/JavaScript%20More/func44.js) 

[Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/22e09c6c8b65005d065caa4e92e252e787f5c3e9/JavaScript%20More/func45.js) 

[Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/22e09c6c8b65005d065caa4e92e252e787f5c3e9/JavaScript%20More/func46.js) 

[Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/22e09c6c8b65005d065caa4e92e252e787f5c3e9/JavaScript%20More/func47.js)

[Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/140791ec0f5a3c8a0b7df7a9631d1c1fb14326c8/JavaScript%20More/func48.js)

### Key Concepts Of JavaScript Garbage Collection

1. JavaScript automatically allocates memory when objects are created and frees it when they are no longer needed. This process is handled by the garbage collector.

2. The primary concept used by garbage collectors is reachability. An object is considered "reachable" if it can be accessed in some way, either directly or indirectly. Reachable objects are not eligible for garbage collection.

3. JavaScript engines use various algorithms to determine which objects are no longer reachable and can be collected. The most common algorithms include: `Mark-and-Sweep`, `Reference Counting`, and `Generational Garbage Collection`.

## Garbage Collection In Practice

1. Memory Leaks

   * Global Variables: Objects referenced by global variables are never collected.

   * Closed-over Variables: Variables captured by closures can cause memory leaks if not managed properly.

   * Event Listeners: If event listeners are not removed properly, they can retain references to objects, preventing their collection.

2. Avoiding Memory Leaks

   * Minimize the use of global variables.

   * Properly manage and clean up event listeners.

   * Use weak references (e.g., WeakMap, WeakSet) for objects that should not prevent garbage collection.

3. Tools For Monitoring

   * Browser Developer Tools: Modern browsers provide developer tools that include memory profiling and heap snapshot features. These tools can help identify memory leaks and understand the behavior of garbage collection.

   * Performance API: The `performance.memory` object provides insight into memory usage in JavaScript environments.

