## JavaScript Data Types & Operators

### Number Data Types

There are two types of numbers are there integer and float type numbers. Example: 12, 555, 23.66, etc. BigInt is a new datatype introduced in **ES20** to store a substantial integer Value. Example: let a = BigInt(419441859849849841954);

The BigInt type is used to represent arbitrary-precision integers, allowing you to work with integers larger than the maximum safe integer size for regular JavaScript numbers **(which is 2^53 - 1)**. [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/fdd6b9118c20013401bfad8aebd645c522a1a3b2/JavaScript/JS15.js)

In regular JavaScript, the range of integer values that can be represented accurately is limited by the maximum safe integer value, which is **2^53 - 1**. This means that integers outside the range of **-9007199254740991 to 9007199254740991** may lose precision when represented as JavaScript numbers. [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/fdd6b9118c20013401bfad8aebd645c522a1a3b2/JavaScript/JS16.js)

For floating-point numbers, JavaScript uses the **IEEE 754** standard to represent them, which allows for a wide range of values but limited precision. The range of representable floating-point numbers in JavaScript is approximately **5 x 10^-324 to 1.7976931348623157 x 10^308**. [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/fdd6b9118c20013401bfad8aebd645c522a1a3b2/JavaScript/JS17.js)

### String Data Types [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/fdd6b9118c20013401bfad8aebd645c522a1a3b2/JavaScript/JS18.js)

The string is a sequence of characters that plays an important role in every programming. For a single character, we use a single quotation(‘’) mark for the string we use a double quotation(“”) mark and tilt (``) symbol. Example: ‘A’, “Lipun”, `MAKS`.

### Boolean Data Types [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/fdd6b9118c20013401bfad8aebd645c522a1a3b2/JavaScript/JS19.js)

The boolean value is used in a conditional statement. In boolean, there are two values true and false. True is for the correct statement which is denoted by 1 and false is for an incorrect statement which is denoted by 0. Example: let a = true; let b = false;

### Null & Undefined Data Types [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/fdd6b9118c20013401bfad8aebd645c522a1a3b2/JavaScript/JS20.js)

A null value is used if you want to give an alternate value for 0 then you can use the null value. During the coding, if you don’t give any value to a variable then during the execution it will show undefined.

### Object [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/fdd6b9118c20013401bfad8aebd645c522a1a3b2/JavaScript/JS21.js)

A complex data type that allows you to store collections of data. An object is an unordered collection of key-value pairs. Can store multiple values as properties and methods. Objects are mutable, meaning their properties can be changed.

### Array [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/fdd6b9118c20013401bfad8aebd645c522a1a3b2/JavaScript/JS22.js)

A special type of object is used for storing ordered collections of values (of any type). Provides methods for performing traversal and mutation operations. Arrays can hold multiple data types.

### Function [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/fdd6b9118c20013401bfad8aebd645c522a1a3b2/JavaScript/JS23.js)

A special type of object that can be called to perform a task. Functions can take inputs and return outputs. Functions are first-class objects in JavaScript, meaning they can be assigned to variables, passed as arguments, and returned from other functions.

### Date [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/fdd6b9118c20013401bfad8aebd645c522a1a3b2/JavaScript/JS24.js)

An object that represents a single moment in time in a platform-independent format. Date objects are created with the new Date() constructor. Provides methods for working with dates and times, including parsing, formatting, and arithmetic operations on dates.

## Difference Between Null VS Undefined VS Undeclared

### Null

1. Definition: null is an assignment value. It can be assigned to a variable to represent "no value" or "empty."
2. Type: The type of null is an object (this is a well-known bug in JavaScript).
3. Usage: It is used when you want to indicate that a variable should have no value intentionally.

```jsx
let value = null;

console.log(value); // null

console.log(typeof value); // "object"
```

### Undefined

1. Definition: undefined means a variable has been declared but has not yet been assigned a value.
2. Type: The type of undefined is undefined.
3. Usage: It is the default value of variables that have just been declared or for function arguments that were not provided.

```jsx
let value;

console.log(value); // undefined

console.log(typeof value); // "undefined"
```

### Undeclared

1. Definition: undeclared variables are those that have not been declared at all using var, let, or const.
2. Usage: Attempting to access an undeclared variable will result in a ReferenceError.

```jsx
console.log(nonExistentVar); // ReferenceError: nonExistentVar is not defined
```

### Key Differences

1. Initialization & Assignment
   * null is explicitly assigned to a variable.
   * undefined is the default value for uninitialized variables.
   * undeclared variables have not been declared in the current scope.

2. Type
   * null is of type object.
   * undefined is of type undefined.

3. Error Handling

   * Accessing a null or undefined variable does not throw an error but may result in null or undefined values respectively.
   * Accessing an undeclared variable throws a ReferenceError.

```jsx

// null example

let foo = null;

console.log(foo); // null

// undefined example

let bar;

console.log(bar); // undefined

// undeclared example

try {

  console.log(baz);

} catch (e) {

  console.log(e); // ReferenceError: baz is not defined

}

```

### Use Cases

1. null: Use `null` when you want to explicitly clear a variable, indicating it has no value.

2. undefined: This typically happens when a variable is declared but not initialized, or when a function parameter is not provided.

3. undeclared: Avoid using undeclared variables to prevent `ReferenceError`. Always declare your variables using `var, let, or const`.

## Difference Between Primitive & Non-Primitive Data Types

### Definition

* Primitive Data Types: Primitive data types are immutable and are stored directly in memory. They include number, string, boolean, null, undefined, symbol, and bigint.

* Non-Primitive Data Types: Non-primitive data types are mutable and stored as memory references. They include objects, arrays, functions, and data, among others.

### Mutability

* Primitive Data Types: Primitive data types are immutable, meaning their values cannot be changed. For example, if you change the value of a variable holding a primitive type, a new value is created in memory.

* Non-Primitive Data Types: Non-primitive data types are mutable, meaning their values can be changed without allocating new memory. Modifying a non-primitive type affects the original value.

### Storage

* Primitive Data Types: Primitive data types are stored directly in memory, usually on the stack.

* Non-Primitive Data Types: Non-primitive data types are stored as references in memory, with the actual data stored on the heap.

### Passing By Values VS Passing By References

* Primitive Data Types: When passed as arguments, primitive data types are passed by value, meaning a copy of the value is passed to the function.

* Non-Primitive Data Types: When passed as arguments, non-primitive data types are passed by reference, meaning the function receives a reference to the original value.

### Equality Comparison

* Primitive Data Types: Primitive data types are compared by value, so two variables with the same value are considered equal.

* Non-Primitive Data Types: Non-primitive data types are compared by reference, so two variables must reference the same object in memory to be considered equal.

## Operators In JavaScript

Before you know about an operator, you need to know about an operand. An Operand is the input values that are used by an Operator to create a resultant output. An Operator can operate on an Operand of any type.

### Unary Operator [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/53d516854a630bc77c4010d0a4feb6e26123e471/JavaScript/JS25.js)

Unary operators in JavaScript are unique operators that consider a single input and carry out all possible operations.

The Unary plus, unary minus, prefix increments, postfix increments, postfix decrements, and prefix decrements are examples of these operators. These operators are either put before or after the operand.

The unary operators are more effective in executing functions than JavaScript; they are more popular. Unary operators are flexible and versatile since they cannot be overridden.

### Increment Operator [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/53d516854a630bc77c4010d0a4feb6e26123e471/JavaScript/JS26.js)

Prefix: The operator uses to inserts one value before the incremental value by one. (++value)

Postfix: The operator inserts one value after the incremental value by one. (value++)

### Decrement Operator [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/53d516854a630bc77c4010d0a4feb6e26123e471/JavaScript/JS27.js)

The prefix operator subtracts one from the value before using it in an expression, as in "--value".

The postfix operator subtracts one from the value after using it in an expression, as in "value--".

### Arithmetic Operator [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/fb7740e32f0b8259fbdc66e4a1f218add1d7d496/JavaScript/JS28.js)

In Arithmetic Operators these are the following operators are there Addition(+), Subtraction(-), Multiplication(*), Division(/), Modulo(%).

### Assignment Operator [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/fb7740e32f0b8259fbdc66e4a1f218add1d7d496/JavaScript/JS29.js)

In Assignment Operator these are the following operators are there Assignment(=), Assignment-Addition(+=), Assignment-Subtraction(-=), Assignment-Multiplication(*=), Assignment-Division(/=), Assignment-Modulo(%=).

### Relational Operator [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/fb7740e32f0b8259fbdc66e4a1f218add1d7d496/JavaScript/JS30.js)

In Relational Operators, these are the following Operators are there Smaller Than(<), Greater Than(>), Smaller Than Equal(<=), Greater Than Equal(>=), Equal-Equal(==), Equal-Equal-Equal(===), Not Equal(!=)

### Bitwise Operator [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/fb7740e32f0b8259fbdc66e4a1f218add1d7d496/JavaScript/JS31.js)

In Bitwise Operator these are the following signs are used AND(&), OR(|), XOR(^), NOT(!). Bitwise operators both are used for integer numbers and boolean values.

### Conditional Or Logical Operator [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/fb7740e32f0b8259fbdc66e4a1f218add1d7d496/JavaScript/JS32.js)

In this operator these are the following operators are used Logical AND(&&), Logical OR(||), Nullish Coalescing Assignment Operator(??).

### Shift Operator [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/fb7740e32f0b8259fbdc66e4a1f218add1d7d496/JavaScript/JS33.js)

Shift Operator is used to shift the values by several defined place values. these are the following signs are used by shift operators. Left-Shift Operator(<<), Right-Shift Operator(>>), Unsigned Right Shift Operator(>>>).

### Power Operator [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/fb7740e32f0b8259fbdc66e4a1f218add1d7d496/JavaScript/JS34.js)

Power Operator is used to find the defined power of any value. The required operator is power(**) which is used as a power operator.

### Ternary Operator [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/fb7740e32f0b8259fbdc66e4a1f218add1d7d496/JavaScript/JS35.js)

It is a type of conditional checking operator where you can print output by checking the condition. The writing style of Ternary Operator is [Condition? Output1: Oujtput2].

### Typeof Operator [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/fb7740e32f0b8259fbdc66e4a1f218add1d7d496/JavaScript/JS36.js)

Typeof operator is used to know about the type of a particular value. we use the “typeof” statement to know about the type of a particular input/value. Checks the type of object.

### Nullish Coalescing Operator [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/fb7740e32f0b8259fbdc66e4a1f218add1d7d496/JavaScript/JS37.js)

This operator returns the right-hand value if the left-hand value is null or undefined. If not null or undefined then it will return the left-hand value.

### Comma Operator

This allows multiple expressions to be evaluated as a single statement. A comma operator is used as a separator for multiple expressions at a place that requires a single expression. When a comma operator is placed in an expression, it executes each expression and returns the rightmost expression.

### Delete Operator

This operator deletes a property from the object. The delete operator deletes both the value of the property and the property itself. After deletion, the property cannot be used before it is added back again. 

The delete operator is designed to be used on object properties. It does not affect variables or functions. The delete operator should not be used on predefined JavaScript object properties. It can crash your application.

### In Operator

This allows checks if the object has the given property. The in operator is an inbuilt operator in JavaScript which is used to check whether a particular property exists in an object or not. It returns a boolean value true if the specified property is in an object, otherwise, it returns false.

### Instanceof Operator

It checks if the object is an instance of a given type. The instanceof operator in JavaScript is used to check the type of an object at run time. It returns a boolean value if true then it indicates that the object is an instance of a particular class; if false then it is not.

### New Operator

Create an instance. A new keyword in JavaScript is used to create an instance of an object that has a constructor function. On calling the constructor function with ‘new’.

### Void Operator

The void keyword in JavaScript is used to evaluate an expression that does not return any value. The void operator is an unary operator that accepts the single operand, which may be of any type. 

The importance of the void keyword comes into role when we just need to evaluate an expression instead of returning its value. It means, that by using it, we can prevent the browser from displaying the result of the execution of the expression.

### Yield Operator

yield keyword is used to resume or pause a generator function asynchronously. A generator function is just like a normal function but the difference is that whenever the function is returning any value, it does it with the help of the ‘yield’ keyword instead of returning it. Yield can’t be called from nested functions or callbacks.

## Difference Between (== VS ===) & (!= VS !==) [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/fb7740e32f0b8259fbdc66e4a1f218add1d7d496/JavaScript/JS38.js)

### (== VS ===)

Assignment Operator `=` is used for assignment. It assigns the value on the right-hand side to the variable on the left-hand side.

The == operator performs type coercion if the operands are of different types before making the comparison. This means that it attempts to convert the operands to the same type before making the comparison. 

The loose equality operator `(==)` can lead to unexpected results due to automatic type conversions. It's often safer to use strict equality `(===)` to ensure that the values and types are the same.

The `===` operator, also known as the strict equality operator, does not perform type coercion. It checks both the value and the type of the operands. Using strict equality `(===)` is generally recommended because it avoids unexpected types of coercion. It provides a more predictable behavior, especially when comparing values of different types.

Assignment vs comparison Remember that `=` is an assignment operator, used to assign values to variables. `==` and `===` are comparison operators used to compare values.

### (!= VS !==)

`!=` (Non-strict inequality): This operator checks for inequality without considering the data type. It performs type coercion if necessary, meaning it converts operands to the same type before making the comparison.

`!==` (Strict inequality): This operator checks for inequality without performing type coercion. It requires both the value and the data type to be the same for the condition to be considered true.

In general, it is recommended to use the strict equality/inequality operators `(=== and !==)` in JavaScript, as they provide more predictable and safer results by avoiding type coercion. However, depending on the specific use case, you might choose to use non-strict equality/inequality operators if type coercion is acceptable and expected.

## How Do You Declare A Variable In JavaScript

1. In JavaScript, you can declare a variable using three different keywords: var, let, and const.

2. Variables declared with var are function-scoped, meaning they are only accessible within the function they are declared in, or globally if declared outside any function.
Variables declared with let are block-scoped, meaning they are only accessible within the block (enclosed by curly braces) they are declared in.

3. Variables declared with const are also block-scoped, but their value cannot be reassigned once initialized. However, if a const variable holds an object or array, the properties or elements of that object or array can still be modified.

4. It's generally recommended to use const by default for variable declarations and only use let when you need to reassign the variable. var is considered outdated and is not commonly used in modern JavaScript code due to its hoisting and scoping quirks.

