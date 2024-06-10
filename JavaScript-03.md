## Var, Let, Const Keywords [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/ed18641f4287c34eb74ee2be9c528b66ba18cf1c/JavaScript/JS4.js)

### Var Keyword

In JavaScript, var is a keyword used to declare a variable. Variables declared with var are function-scoped or globally scoped if declared outside any function.

### Let Keyword

The Let keyword is used to declare the variable locally. If you use the let keyword to declare a variable then the variable can be accessible locally and it is changeable as well. You can’t redeclare the variable if you use the let keyword but you can reassign the variable. Let type variables have a block level of scope. Before use of the variable, you have to initialize the variable. Users can redeclare the variable inside the block.

### Const Keyword

The Const keyword is used to declare variables locally. If you use const to declare a variable then the variable will be accessible within the block. A variable declared using const values can’t be reassigned. So user should assign the value while declaring the variable.

## Var vs Let vs Const

### var [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/ed18641f4287c34eb74ee2be9c528b66ba18cf1c/JavaScript/JS5.js)

**Function-scoped** Variables declared with var are function-scoped, meaning they are only accessible within the function they are declared in, or globally if declared outside any function.

**Hoisting** Variables declared with var are hoisted to the top of their scope, which means they are available for use before they are declared.

**Can be redeclared and reassigned** Variables declared with var can be redeclared and reassigned within their scope.

### let [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/ed18641f4287c34eb74ee2be9c528b66ba18cf1c/JavaScript/JS6.js)

**Block-scoped** Variables declared with let are block-scoped, meaning they are only accessible within the block (enclosed by curly braces) they are declared in.

**Hoisting** Variables declared with let are hoisted to the top of their block, but they are not initialized until their actual declaration.

**Cannot be redeclared** Variables declared with let cannot be redeclared within the same block scope, but they can be reassigned.

## const [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/ed18641f4287c34eb74ee2be9c528b66ba18cf1c/JavaScript/JS7.js)

**Block-scoped** Like let, variables declared with const are block-scoped. 

**Hoisting** Variables declared with const are also hoisted to the top of their block, but like let, they are not initialized until their actual declaration.

**Cannot be reassigned or redeclared** Variables declared with const cannot be reassigned or redeclared within the same block scope. However, if a const variable holds an object or array, the properties or elements of that object or array can still be modified.

## Hoisting In JavaScript [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/b40dd6f6cc3462f96ffff3d05102f937c6882f37/JavaScript/JS8.js)

Hoisting is JavaScript's default behavior of moving declarations to the top. In JavaScript, a variable can be declared after it has been used. In other words; a variable can be used before it has been declared. Hoisting is JavaScript's default behavior of moving all declarations to the top of the current scope (to the top of the current script or the current function).

Variables defined with let and const are hoisted to the top of the block, but not initialized. Meaning: The block of code is aware of the variable, but it cannot be used until it has been declared. Using a let variable before it is declared will result in a ReferenceError.

## Temporal Dead Zone In JavaScript [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/b40dd6f6cc3462f96ffff3d05102f937c6882f37/JavaScript/JS9.js)

The Temporal Dead Zone (TDZ) in JavaScript refers to the period between the start of the scope (block, function, or module) and the actual declaration of a variable, during which accessing the variable results in a ReferenceError.

The TDZ occurs with let and const declarations due to their behavior of not being initialized until the actual declaration statement is encountered in the code. This means that while the variable exists in the scope, it cannot be accessed or assigned a value until the declaration statement is reached.

## Variables In JavaScript

A JavaScript variable is simply the name of the storage location. There are two types of variables in JavaScript. Variable names must start with a letter (A to Z or a to Z), underscore(_), or dollar ($) sign. After the first letter, we can use digits (0 to 9) for example num1, n2nu. JavaScript variables are case-sensitive.

### Local Variable [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/b40dd6f6cc3462f96ffff3d05102f937c6882f37/JavaScript/JS10.js)

A JavaScript local variable is declared inside a block or function. it is accessible within the function or block only.

### Global Variable [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/b40dd6f6cc3462f96ffff3d05102f937c6882f37/JavaScript/JS11.js)

A global variable is accessible from any function. A variable declared outside the function or declared with a window object is known as a global variable.

### Static Variable [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/b40dd6f6cc3462f96ffff3d05102f937c6882f37/JavaScript/JS12.js)

In the context of JavaScript, a static variable is often emulated using a closure – a function that "closes over" its lexical scope, allowing variables to persist even after the function has finished executing.

### Instance Variable [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/b40dd6f6cc3462f96ffff3d05102f937c6882f37/JavaScript/JS13.js)

An instance variable, in the context of object-oriented programming, is a variable that is associated with a specific instance of a class. Each instance of the class has its copy of the instance variable, and changes to the instance variable in one instance do not affect the same variable in other instances.

## Case Sensitive In JavaScript

JavaScript is case-sensitive, meaning that it distinguishes between uppercase and lowercase letters. This applies to variable names, function names, and other identifiers. For example, `myVariable` and `MyVariable` would be considered two different variables. It's important to be consistent with casing to avoid errors in your code.

## Undefined vs Null Value vs Undeclared In JavaScript [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/0fc7c09c33b4277db7e0ec000353e33e753e84fd/JavaScript/JS14.js)

In JavaScript, `undefined` is a primitive value that is automatically assigned to variables that have been declared but not initialized or to function parameters that have no arguments passed to them. It indicates the absence of a value.

`null`, on the other hand, is also a primitive value that represents the intentional absence of any object value. It is often used to explicitly indicate that a variable does not point to any object or that a function returns no meaningful value.

Variables that have not been declared at all are considered "undeclared." If you try to access such a variable, it will result in a ReferenceError. It's important to note the distinction between these concepts, as they have different meanings and implications in JavaScript.

