# Translator
A translator defines a process that converts a source language to a specific target language. When we add a translator to a system, the translator converts the binary number system to the specific target language which is understandable by human beings. 
There are so many types of translators are there and it differs because of their procedure of translating process. But in a computer system, we specifically use three types of translators there are as following
1. Compiler
2. Interpreter
3. Assembler

# Compiler
The compiler is a source code or software that performs the translating process in a system, and it reads a program written in one language known as the source language and converts it into a specific target language. Normally the compiler reads the high-level language which is the source language, and it translates into the low-level language which is low-level or machine-level language. 
So, in the procedure of compiler, it reads the whole source language at a time for translation and during the translation, it detects the error in the source language and shows the error to the user to solve it. After the conversion of the source to the target language perform the further input-output operation for process execution.

# Interpreter
An interpreter is also software that is used for translating but the procedure of the interpreter is different from the compiler. The procedure of the interpreter is it translates each statement of a source code at a time along with executing the operation of the source language and finding the output because it takes one statement for translation at a single clock cycle, so the advantage is it detects the error very frequently than the compiler.

# Assembler
Sometimes compiler during translation produces the assembly language as an output so to process the assembly language we use the assembler which converts the assembly language to machine-level language. In assembly language, the production of output is very frequent and easy, and also the debugging process in assembly language is easier than in other languages.

# Why Java Is Both a Compiled & Interpreted Type Language?
## Compilation
Java source code (.java files) is first compiled by the Java compiler (javac) into an intermediate form called bytecode (.class files). This bytecode is platform-independent, meaning it can run on any system that has a Java Virtual Machine (JVM) implemented for that platform.

## Interpretation
The JVM then interprets the bytecode and executes it on the host machine. The JVM can also use a Just-In-Time (JIT) compiler to translate the bytecode into native machine code at runtime, which improves performance by allowing the execution of native code directly.

## Advantages Of This Approach
1. **Platform Independence:** Bytecode can be run on any machine with a JVM, making Java programs portable.
2. **Performance:** The combination of interpretation and JIT compilation allows Java to achieve a good balance between execution speed and platform independence.
3. **Security:** The JVM provides a controlled environment, adding a layer of security by preventing harmful operations.

**Writing Code:** Developers write Java code in `.java` files.

**Compilation:** The `javac` compiler compiles the `.java` files into `.class` files containing bytecode.

**Execution:** The JVM loads the bytecode and either interprets it or compiles it to native machine code using the JIT compiler, depending on the execution environment and the frequency of code execution.
