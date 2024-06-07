# TypeScript

TypeScript is a statically typed superset of JavaScript developed and maintained by Microsoft. It adds optional static typing to the language, which can help catch errors at compile time rather than at runtime.

# Key Features

1. **Static Typing:** 

TypeScript allows developers to define types for variables, function parameters, and return values. This helps catch errors during development and provides better tooling support.

2. **Type Inference:** 

TypeScript can automatically infer types when they are not explicitly defined, which makes the code more concise while still benefiting from type checking.

3. **Interfaces:** 

Interfaces in TypeScript are used to define the shape of objects, ensuring that objects adhere to a specific structure.

4. **Generics:**

Generics allow you to write reusable components that can work with any data type, providing greater flexibility and type safety.

5. **Modules:**

TypeScript supports ES6 modules, which help organize and manage code by splitting it into reusable pieces.

6. **Type Aliases:**

Type aliases are used to create a new name for an existing type, making the code more readable and maintainable.

7. **Enums:**

Enums provide a way to define a set of named constants, making the code more descriptive and easier to understand.

8. **Access Modifiers:**

TypeScript supports access modifiers like public, private, and protected to control the visibility of class members.

9. **Namespaces:**

Namespaces are used to organize code into logical groups, preventing global scope pollution.

10. **Decorators:** 

Decorators are a special kind of declaration that can be attached to a class, method, accessor, property, or parameter. They are used to modify the behavior of these elements.

# Advantages Of TypeScript

1. **Improved Code Quality:**

Static typing helps catch errors early in the development process, reducing the likelihood of runtime errors.

2. **Enhanced Developer Experience:**

TypeScript provides better tooling support, including autocompletion, navigation, and refactoring.

3. **Scalability:** 

TypeScript makes it easier to manage large codebases by providing a clear structure and type safety.

4. **Interoperability:** 

TypeScript is a superset of JavaScript, which means any valid JavaScript code is also valid TypeScript code. It can seamlessly integrate with existing JavaScript libraries and frameworks.

5. **Documentation:** 

Type annotations serve as a form of documentation, making the code more understandable for other developers.

# Procedure To Implement TypeScript

1. Install Node JS from any internet browser.
2. Install any code editor recommended one is `VS Code`.
3. Inside the `VS Code` open `Terminal` and install the `TypeScript` globally using the command `npm I -g typescript`.

# Key Feature Of `tsc`

1. **Compilation:** 

`tsc` translates TypeScript code into JavaScript. By default, it compiles to ES3 (ECMAScript 3) JavaScript, but this can be configured to target newer versions like ES5, ES6/ES2015, or later.

2. **Type Checking:** 

During the compilation process, `tsc` performs static type checking. It helps catch type errors and other potential issues before the code is run, improving code quality and reducing bugs.

3. **Configuration:** 

The behavior of `tsc` can be customized using a `tsconfig.json` file. This file allows developers to specify compiler options, root files, and the project's compilation context.

4. **Watch Mode:** 

`tsc` can be run in watch mode using the `--watch` or `-w` flag. This mode recompiles TypeScript files automatically whenever they change, facilitating a smoother development process.

5. **Incremental Compilation:** 

The TypeScript compiler supports incremental compilation, which speeds up the compilation process by only recompiling changed files.

**Install TypeScript Globally**

`npm install -g typescript`

**Or, Install TypeScript Locally In Your Project**

`npm install --save-dev typescript`

**Compile a single TypeScript file**

`tsc filename.ts`

**Compile TypeScript files specified in a tsconfig.json file**

`tsc`

**Compile and watch for changes**

`tsc --watch`

**Compiles the specified file and watches for changes**

`tsc filename -w`

**Generate a `tsconfig.json` file with default configurations.**

`tsc --init`

**Compiles all files in the project as defined in `tsconfig.json` and watches for changes.**

`tsc -w`