## Data Types In Java

It indicates the type of value to be stored and the memory requirement of the variable.  In Java, data types are used to define the kind of data that can be stored in variables. Java is a statically typed language, meaning that every variable must be declared with a specific data type before it can be used. This helps ensure type safety in detecting errors at compile time. Java data types can be broadly categorized into two groups: Primitive Data Types and Non-Primitive Data Types.

### Primitive Data Types [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/55ddc48a50192e46e7fc4a1d027f3ae3ec8e1671/Java/Java2.java)

Primitive data types are the most basic data types available in Java. They are predefined by the language and named by a reserved keyword. There are eight primitive data types in Java:

1. byte: size: `8-bit`, range: `-128 to 127`

2. short: size: `16-bit`, range: `-32,768 to 32,767`

3. int: size: `32-bit`, range: `-2^31 to 2^31 - 1`

4. Long: size: `64-bit`, range: `-2^63 to 2^63 - 1`

5. float: size: `32-bit` IEEE 754 floating point, range: `±3.40282347E+38F` (up to 6-7 decimal digits)

6. double: size: `64-bit` IEEE 754 floating-point, range: `±1.79769313486231570E+308` (up to 15 decimal digits)

7. Boolean: size: `1-bit`, range: `true and false`

8. char: size: `16-bit`, range: `0 to 65,535`

### Non-Primitive Data Types [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/55ddc48a50192e46e7fc4a1d027f3ae3ec8e1671/Java/Java3.java) [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/55ddc48a50192e46e7fc4a1d027f3ae3ec8e1671/Java/Java4.java)

Non-primitive data types, also known as reference types, are more complex data types and are derived from classes. Unlike primitive data types, which store actual values, non-primitive data types store references to the objects. These data types include classes, arrays, and interfaces.

1. String: Represents a sequence of characters. Used to create and manipulate strings.

2. Array: Represents a collection of similar type elements that can be accessed by index. Used to store multiple values in a single variable.

3. Enum: To define a fixed set of named constants. Type safety, readability, maintainability, and the ability to include methods and fields.

4. Class Objets:  Instances of user-defined classes.  Used to create objects that contain both state (fields) and behavior (methods).

5. Interfaces: Abstract types that allow the definition of methods without implementing them. Used to achieve abstraction and multiple inheritance.

## Operators In Java

An operator acts on one or more operands. There are three types of operators used in Java language.
1. UNARY OPERATOR
2. TERNARY OPERATOR
3. BINARY OPERATOR

### Unary Operator

an operator that acts on one operand is called a unary operator.

### Increment & Decrement Operator [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/82dcb92d84ad83d2b0bc51c6eef3e99af07e2315/Java/Java5.java) [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/82dcb92d84ad83d2b0bc51c6eef3e99af07e2315/Java/Java6.java)

The increment decrement operator can be applied to all integers and floating point data types. This can be used as a `prefix (--x, ++x) or postfix(x--, x++)`. The value will be stored in the corresponding variables in the pre-increment and pre-decrement first operation. In post-increment and post-decrement, the first value will be stored in the corresponding variables after that the operation will be performed on the respective values.

### Ternary Operator [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/82dcb92d84ad83d2b0bc51c6eef3e99af07e2315/Java/Java7.java)

Ternary operators are applied to three operands. This conditional operator `(? :)` decides based on the first expression, which of the two expressions to be evaluated.

### Binary Operator

1. Arithmetic Operator `(+,-,*,/,%)` [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/51604bdc273926800242879865cc9a822d2e3b52/Java/Java8.java)
2. Relational Operator `(>, <, >=, <=, ==, !=,)` [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/51604bdc273926800242879865cc9a822d2e3b52/Java/Java9.java)
3. Assignment Operator `(+=, -=, *= , /=, %=, |=, &=, ^=, ||=, &&=, >>=, <<=, >>>=)` [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/51604bdc273926800242879865cc9a822d2e3b52/Java/Java14.java)
4. Shift Operator `(>>, <<, >>>)` [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/51604bdc273926800242879865cc9a822d2e3b52/Java/Java13.java)
5. Conditional Operator `(||, &&)` [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/51604bdc273926800242879865cc9a822d2e3b52/Java/Java11.java)
6. Logical Operator `(|, &, ^, !)` [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/51604bdc273926800242879865cc9a822d2e3b52/Java/Java10.java)
7. Bitwise Operator `(|, &, ^, ~)` [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/51604bdc273926800242879865cc9a822d2e3b52/Java/Java12.java)

## Literals & Type Casting In Java

### Literals [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/1889ad1ef5a7cdd2909e1530f3fff1026a84ba55/Java/Java15.java)

A literal is a value that can be passed to a variable or constant in a program. literals can be numeric, boolean, character, string, or null literals. Literals are represented in binary, decimal, octal, and hexadecimal notation. These literals can be assigned to all numeric types in Java including char data type. 

1. Binary Literals Binary literals are the combination of 0’s and 1’s. binary literals can be assigned to variables and must be prefixed with “0b”/”0B”.

2. Octal Literals In the case of octal literal we have to specify the value must be prefixed with zero(0) and the digits from 0 to 7.

3. HexaDecimal Literals In hexadecimal literals are prefixed with “0x” or “0X”. the digits 0 to 9 and A to F.

4. Integer Literals these are by default int. To define them as long data types we can place a suffix of “L” or “l” after the number for instance. At Java version 7 onwards the readability of literals can be enhanced by using underscore with numeric literals.

5. Char Literals a single character is enclosed in single quotes. You can also use the prefix “\u” followed by four hexadecimal digits representing the 16-bit Unicode character. 

6. Boolean Literal this specified as either true or false. By default, it takes the value true or false. 

7. Null Literals the null literal is assigned to object reference variables.

8. String Literals consist of zero or more characters within double quotes.

### Type Casting In Java [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/1889ad1ef5a7cdd2909e1530f3fff1026a84ba55/Java/Java16.java)

It is defined as when one type of value is assigned to another type of variable known as type casting. It is two types `implicit type casting` and `explicit type casting`.

**Implicit type casting**

when the type conversion between two data types is done automatically known as implicit type casting. Automatic type conversion will take place when the destination data type is larger than the source data type. `byte -> char -> int -> long -> float -> double`

**Explicit type casting** 

when two data types are not compatible or the source type is larger than the destination data type then we must use a cast. `double -> float -> long -> int -> short -> byte`
