## Comments & Statements In JavaScript [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/aaac434ad10f110ff0973823e1cbc3e712a233c0/JavaScript/JS2.js)

In every programming, comment lines are used to describe the source code. During the execution of the programming, the translator ignores the comment lines and only translates the source code statements from the programming file. Comments are of two types `Single Line Comment` & `Multi Line Comment`. Single-line comments are used for small descriptions and single statements of code. For writing the single line comment you need to add `//` before the line starts. Example: `//this is a single-line comment.

Multi-line comments are used for large descriptions. Generally, we used the multi-line comment for a description of the entire source code file, describing any programming concept in that source code file. the writing style of the multi-line comment is before you start writing the comment line use `/*` this symbol and after the end of the comment use the `*/` symbol to complete the entire multi-line comment line. Example: `/*this is a multi-line comment*/`

In programming we write multiple lines of code to execute that program so during writing the program generally we write the program in a block or use single line source code. During the block, we use `{` at starting of the block and use `}` at the end of the block. But in the case of single-line source code, each line is called a statement. During coding it is mandatory to use `;` at the end of the single-line source code.

## First JavaScript Program [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/51604bdc273926800242879865cc9a822d2e3b52/JavaScript/JS1.js)

Hello World program. in this program, you need to print Hello World in the console. To print the hello world in JavaScript just you need to write `console.log(“hello world”);` For execution in any terminal or command prompt(cmd) the syntax is `node filename.js`.

## User Input In JavaScript [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/aaac434ad10f110ff0973823e1cbc3e712a233c0/JavaScript/JS3.js)

In JavaScript, you can capture user input from various sources, such as forms, keyboard events, or mouse clicks. Form Input is to capture user input from a form, you can use the input element along with event listeners. Keyboard Input You can capture keyboard input using the keydown, keypress, or keyup events.

Mouse Input To capture mouse clicks, you can use the click event. For example, to capture a button click. Event Object is using the event object to access the user input. The event object contains information about the event, such as the target element and the key pressed. You can use this information to handle user input accordingly.

## How A JavaScript Code Execute 

1. Parsing and Compilation
    * JavaScript code is parsed by the JavaScript engine (like V8, SpiderMonkey, etc.).
    * The parsed code is compiled into bytecode or machine code.

2. Execution Context Creation
   * Global execution context is created for the global scope.
   * Function execution contexts are created for each function invocation.

3. Execution Stack (Call Stack)
    * The call stack maintains the order of execution contexts.
    * When a function is called, its execution context is pushed onto the stack.
    * When a function completes, its execution context is popped from the stack.

4. Memory Allocation
    * Variables and functions are allocated memory in the creation phase.
    * Variables are initially set to undefined (hoisting).

5. Execution Phase
     * Code is executed line by line within the current execution context.
     * Variable values are assigned, functions are invoked, and expressions are evaluated.

6. Asynchronous Operation
     * Operations like setTimeout, Promises, and AJAX are sent to the Web APIs.
     * The event loop continuously checks the call stack and the callback queue.
     * When the call stack is empty, the event loop pushes callbacks from the callback queue to the call stack.

7. Event Loop and Callback Queue
     * The event loop ensures asynchronous operations are executed after the main code.
     * The callback queue holds ready-to-execute callback functions.

8. Web Workers
    * For multi-threading, web workers can execute scripts in background threads.

## Execution Flow Diagram

1. Parse and compile code.

2. Create a global execution context.

3. Push global execution context onto the call stack.

4. Allocate memory for variables and functions.

5. Execute code line by line.

6. For each function call:
    1. Create function execution context.
    2. Push function execution context onto the call stack.
    3. Allocate memory and execute function code.
    4. Pop function execution context of the call stack.

7. Handle asynchronous operations:
    1. Delegate to Web APIs.
    2. Push callbacks to the callback queue.

8. The event loop processes the callback queue when the call stack is empty.

9. Use web workers for parallel execution if necessary.



