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
