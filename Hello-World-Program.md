# First Java Program
[First Java Program](https://www.notion.so/Hello-World-Program-642194c9722b4bfdb28bba25d38d67d4?pvs=4#56aacc2229a848de8d82424d9e3bb70d)

[First Java Program Code](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/05015bd1320edfa81e9ab966c232ded2463c1840/Java/Java1.java)

**public class Java1 {**

This declares a public class named `Java1`. The `public` keyword means the class is accessible from other classes, and `class` is the keyword to define a class in Java.

**public static void main(String args[]) {**

This defines the `main` method, which is the entry point for the program. `public` makes it accessible from anywhere, `static` allows it to be called without creating an instance of the class, and `void` means it does not return any value. `String args[]` is an array of `String` objects that can store command-line arguments.

**System.out.println("Welcome To Java Programming Language");**

This line prints the string `"Welcome To Java Programming Language"` to the console. `System.out` is a standard output stream, and `println` is a method that prints the given string followed by a new line.

**}**

This closes the `main` method.

**}**

This closes the `Java1` class.

_**In java (;) semicolon is used to end a statement or an operation we use this semicolon numerous time when we write some code in a programming language.**_

# Compile Time Error Vs Run-Time Error
## Compile Time Error
1. Errors are detected by the compiler during the compilation process before the program is executed.
2. These errors are caught by the compiler and must be resolved before the program can be successfully compiled and run.
3. Example
- **Syntax Errors:** Mistakes in the use of the programming language (e.g., missing semicolons, misspelled keywords).
- **Type Errors:** Incompatible data types (e.g., assigning a string to an integer variable).
- **Declaration Errors:** Using variables or methods that have not been declared.
- **Scope Errors:** Referencing variables outside their declared scope.
4. The program cannot be executed until all compile-time errors are fixed.
## Run-Time Error
1. Errors that occur during the execution of the program, after it has successfully compiled.
2. These errors are not detected by the compiler but occur when the program is running.
3. Example
- **Null Pointer Exception:** Trying to access an object through a null reference.
- **Array Index Out of Bounds Exception:** Accessing an array element with an invalid index.
- **Arithmetic Exception:** Division by zero.
- **Class Cast Exception:** Improper casting of objects.
4. The program may compile successfully but will crash or produce incorrect results during execution.
## Key Difference
- **Timing:** Compile-time errors occur before execution, while run-time errors occur during execution.
- **Detection:** Compile-time errors are caught by the compiler; run-time errors are caught during program execution.
- **Resolution:** Compile-time errors must be fixed before running the program; run-time errors may require debugging and handling in the code (e.g., using try-catch blocks).