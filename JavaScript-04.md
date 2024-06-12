## JavaScript Data Types & Operators

### Number Data Types

There are two types of numbers are there integer and float type numbers. Example: 12, 555, 23.66, etc. BigInt is a new datatype introduced in **ES20** to store a substantial integer Value. Example: let a = BigInt(419441859849849841954);

The BigInt type is used to represent arbitrary-precision integers, allowing you to work with integers larger than the maximum safe integer size for regular JavaScript numbers **(which is 2^53 - 1)**. [Click Here]()

In regular JavaScript, the range of integer values that can be represented accurately is limited by the maximum safe integer value, which is **2^53 - 1**. This means that integers outside the range of **-9007199254740991 to 9007199254740991** may lose precision when represented as JavaScript numbers. [Click Here]()

For floating-point numbers, JavaScript uses the **IEEE 754** standard to represent them, which allows for a wide range of values but limited precision. The range of representable floating-point numbers in JavaScript is approximately **5 x 10^-324 to 1.7976931348623157 x 10^308**. [Click Here]()

### String Data Types [Click Here]()

The string is a sequence of characters that plays an important role in every programming. For a single character, we use a single quotation(‘’) mark for the string we use a double quotation(“”) mark and tilt (``) symbol. Example: ‘A’, “Lipun”, `MAKS`.

### Boolean Data Types [Click Here]()

The boolean value is used in a conditional statement. In boolean, there are two values true and false. True is for the correct statement which is denoted by 1 and false is for an incorrect statement which is denoted by 0. Example: let a = true; let b = false;

### Null & Undefined Data Types [Click Here]()

A null value is used if you want to give an alternate value for 0 then you can use the null value. During the coding, if you don’t give any value to a variable then during the execution it will show undefined.

### Object [Click Here]()

A complex data type that allows you to store collections of data. An object is an unordered collection of key-value pairs. Can store multiple values as properties and methods. Objects are mutable, meaning their properties can be changed.

### Array [Click Here]()

A special type of object is used for storing ordered collections of values (of any type). Provides methods for performing traversal and mutation operations. Arrays can hold multiple data types.

### Function [Click Here]()

A special type of object that can be called to perform a task. Functions can take inputs and return outputs. Functions are first-class objects in JavaScript, meaning they can be assigned to variables, passed as arguments, and returned from other functions.

### Date [Click Here]()

An object that represents a single moment in time in a platform-independent format. Date objects are created with the new Date() constructor. Provides methods for working with dates and times, including parsing, formatting, and arithmetic operations on dates.

## Difference Between Null VS Undefined VS Undeclared

### Null [Click Here]()

1. Definition: null is an assignment value. It can be assigned to a variable to represent "no value" or "empty."
2. Type: The type of null is object (this is a well-known bug in JavaScript).
3. Usage: It is used when you want to intentionally indicate that a variable should have no value.

### Undefined [Click Here]()

1. Definition: undefined means a variable has been declared but has not yet been assigned a value.
2. Type: The type of undefined is undefined.
3. Usage: It is the default value of variables that have just been declared or for function arguments that were not provided.

### Undeclared [Click Here]()

1. Definition: undeclared variables are those that have not been declared at all using var, let, or const.
2. Usage: Attempting to access an undeclared variable will result in a ReferenceError.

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
