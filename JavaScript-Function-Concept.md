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

## Lexical Scope, Global Scope, Function Scope, Block Scope, Local Scope

### Lexical Scope [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/c39df1797a1b7f111fc439ff9d7f4973084b0051/JavaScript%20More/func3.js)

Lexical scope in JavaScript means the scope of a variable is determined by its position in the source code. A function captures its lexical scope, accessing variables from its scope and any outer scopes. This ensures predictable variable resolution based on the code structure rather than the call stack at runtime.

### Global Scope [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/c39df1797a1b7f111fc439ff9d7f4973084b0051/JavaScript%20More/func4.js)

Variables declared outside of any function or block have a global scope. They can be accessed from anywhere in the code, including within functions or blocks. A variable declared outside a function becomes GLOBAL. A global variable has a Global Scope: All scripts and functions on a web page can access it. 

Variables declared Globally (outside any function) have Global Scope. Global variables can be accessed from anywhere in a JavaScript program. Variables declared with var, let and const are quite similar when declared outside a block. They all have a Global Scope.

### Function Scope [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/c39df1797a1b7f111fc439ff9d7f4973084b0051/JavaScript%20More/func5.js)

Variables declared inside a function have a scope limited to that function. They cannot be accessed from outside the function.  A variable declared outside a function becomes GLOBAL. A global variable has a Global Scope: All scripts and functions on a web page can access it. 

Variables declared Globally (outside any function) have Global Scope. Global variables can be accessed from anywhere in a JavaScript program. Variables declared with var, let and const are quite similar when declared outside a block. They all have a Global Scope.

### Block Scope [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/c39df1797a1b7f111fc439ff9d7f4973084b0051/JavaScript%20More/func6.js)

With the introduction of ES6, the let and const keywords allow variables to be block-scoped. Variables declared using let or const are limited to the block (enclosed by curly braces) in which they are defined. Before ES6 (2015), JavaScript had only Global Scope and Function Scope. 
ES6 introduced two important new JavaScript keywords: let and const. These two keywords provide Block Scope in JavaScript. Variables declared inside a { } block cannot be accessed from outside the block: Variables declared with the var keyword can NOT have block scope. Variables declared inside a { } block can be accessed from outside the block.

### Local Scope [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/c39df1797a1b7f111fc439ff9d7f4973084b0051/JavaScript%20More/func7.js)

Local scope in JavaScript refers to the scope that is created within a function. Variables declared within a function are local to that function and cannot be accessed from outside the function. These variables are said to have "function scope."

Local scope is the context within which a variable is accessible, defined by the boundaries of a function. Variables declared with var, let, or const inside a function are confined to that function and are not visible or accessible from outside the function. 

Variables declared within a JavaScript function, become LOCAL to the function. Local variables have Function Scope: They can only be accessed from within the function. Since local variables are only recognized inside their functions, variables with the same name can be used in different functions. Local variables are created when a function starts and deleted when the function is completed.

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
