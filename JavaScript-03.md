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



