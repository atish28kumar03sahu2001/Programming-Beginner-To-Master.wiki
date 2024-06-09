## Programming Language

In a computer system, we use the programming language to perform a certain kind of operation or we create a process that is executed by the computer system. It is a way of communicating between a human/user/programmer and a computer system.

Network programming is the act of using computer code to write programs or processes that can communicate with other programs or processes across a network.

program is a robot without hardware that performs tasks without human help. computer program is a list of instructions also called a statement. statement = sentence in English. every statement is executed one by one. In programming the statement finished with a semicolon(;).

## Web Development

Web refers to websites, web pages, or anything that works over the internet. Development refers to building the application from scratch. Web development refers to the creating, building, and maintaining of websites. It includes aspects such as web design, web publishing, web programming, and database management. It is the creation of an application that works over the internet i.e. websites. Web Development has two types: 

Front End Development The part of a website where the user interacts directly is termed as front end. It is also referred to as the ‘client side’ of the application. Example: HTML, CSS, JS, etc. Back-End Development Backend is the server side of a website. It is part of the website that users cannot see and interact with. It is the portion of software that does not come in direct contact with the users. It is used to store and arrange data. Examples: Node.js, Express.js, PHP, Java(Spring Boot), etc.

## Scripting Type Programming Language

A script or scripting language is a computer language that does not need the compilation step and is rather interpreted one by one at runtime. It is where the script is written and where instructions for a run-time environment are written. In contrast to programming languages that are compiled first before running, scripting languages do not compile the file and execute the file without being compiled. Examples: JavaScript, bash, Ruby, Node.js, Perl, etc.

## JavaScript Programming Language

JavaScript is a lightweight object-oriented programming language that is used by several websites for scripting webpages. it is an interpreted, full-fledged programming language that enables dynamic interactivity on websites when applied to an HTML document.

It was introduced in the year 1995 for adding programs to the webpages in the Netscape Navigator browser. Since then, it has been adopted by all other graphical web browsers. With JavaScript, users can build modern web applications to interact directly without reloading the page every time. The traditional website uses JS to provide several forms of interactivity and simplicity.

JavaScript is used to create client-side dynamic pages. JavaScript is an Object-based scripting language that is lightweight and cross-platform. JavaScript is not a compiled language, but it is a translated language. The JavaScript translator is responsible for translating the JavaScript code for the web browser.

JavaScript is a lightweight object-oriented programming language that is used by several websites for scripting webpages it is an interpreted full-fledged programming language that enables dynamic interactivity on websites when applied to an HTML document. JavaScript has no connectivity with Java programming language. The name was suggested and provided in the times when Java was gaining popularity in the market. In addition to web browsers databases such as Couch DB and Mongo DB use JavaScript as their scripting and query language. “JavaScript is Single threaded and Event drive.”

## Features Of JavaScript

1. All popular web browsers support JavaScript as they provide built-in execution environments. 

2. JavaScript follows the syntax and structure of the C programming language. Thus it is a structured programming language.
3. JavaScript is a weakly typed language, where certain types are implicitly cast. 

4. JavaScript is an Object-Oriented Programming language wherever it is also used as prototypes rather than using classes for inheritance.

5. It is a light-weighted and interpreted language. It is a case-sensitive language. JavaScript is supportable in several operating systems including Windows and MacOS, etc. 

6. It provides good control to the users over the web browsers.

## Application Of JavaScript

JavaScript is used to create interactive websites. It is mainly used for.

1. Client-Side Validation.

2. Dynamic drop-down menus.

3. Displaying Date and Time.

4. Displaying pop-up windows and dialog boxes.

5. Displaying clocks etc.

### Is JavaScript Single Threaded or Multi-Threaded?

JavaScript is primarily a single-threaded language, meaning it has a single call stack, so it can execute only one task at a time. This single-threaded nature is due to its use in web browsers, where a single thread simplifies the execution of JavaScript code, helping avoid complex issues like race conditions.

However, JavaScript can manage concurrency through its event-driven model and the use of asynchronous programming, mainly via callbacks, promises, and the async/await syntax. These mechanisms allow JavaScript to handle multiple operations concurrently without blocking the main thread.

In addition to its single-threaded nature, JavaScript can utilize web workers (in the browser environment) or worker threads (in Node.js) to perform tasks in parallel. Web workers and worker threads run in the background on separate threads, enabling JavaScript to handle more complex, CPU-intensive operations without freezing the user interface.

**Summary**

1. Single-Threaded: JavaScript has a single call stack, executing one task at a time.

2. Asynchronous Programming: Manages concurrency through callbacks, promises, and async/await.

3. Web Workers/Worker Threads: Allow parallel execution of tasks in separate threads.

This combination of single-threaded execution with asynchronous capabilities and additional worker threads provides JavaScript with the ability to handle a variety of tasks efficiently while maintaining simplicity in its core execution model.

## JavaScript Compiled Or Interpreted

JavaScript is typically classified as an interpreted language because it is executed line by line by the JavaScript engine. However, modern JavaScript engines use various optimization techniques, including Just-In-Time (JIT) compilation, to improve performance.

In JIT compilation, JavaScript code is first interpreted, and then the engine identifies parts of the code that are used frequently (hot code) and compiles them into optimized machine code for faster execution. This means that while JavaScript is technically interpreted, the presence of JIT compilation blurs the line between interpreted and compiled languages.

## JavaScript V8 Engine

The V8 engine is an open-source JavaScript engine developed by Google. It is written in C++ and is widely used in Google Chrome and Node.js. V8 is designed for speed and efficiency, using a combination of techniques including Just-In-Time (JIT) compilation to optimize performance. One of the key features of V8 is its ability to compile JavaScript code into optimized machine code, which can significantly improve execution speed. 
V8 also includes a garbage collector to manage memory allocation and deallocation, enhancing overall performance. In summary, V8 is a critical component of modern web development, providing fast and efficient JavaScript execution in both browser and server environments.

## Java VS JavaScript

1. **Purpose and Usage**

Java is a general-purpose programming language often used for building large-scale enterprise applications, mobile apps (Android), and server-side applications. JavaScript, on the other hand, is primarily used for front-end web development to make web pages interactive and dynamic. It's also widely used in the back end (Node.js) and for mobile app development (React Native).

2. **Syntax**

While both languages share some syntax similarities, they are fundamentally different. Java uses a statically typed syntax, meaning you must declare the type of a variable when it is created and cannot change it later. JavaScript, on the other hand, is dynamically typed, allowing you to change the type of a variable at runtime.

3. **Execution Environment**

Java applications are typically compiled into bytecode, which is then executed by the Java Virtual Machine (JVM). JavaScript, on the other hand, is executed by the JavaScript engine in the browser or server environment.

4. **Concurrency**

Java has built-in support for multithreading and concurrency, making it suitable for building applications that require parallel processing. JavaScript, until the introduction of features like Web Workers and the async/await syntax, was primarily single-threaded.

5. **Ecosystem**

Java has a vast ecosystem of libraries, frameworks (e.g., Spring, Hibernate), and tools that support various types of applications. JavaScript also has a rich ecosystem with libraries (e.g., React, Angular, Vue.js) and frameworks (e.g., Node.js) that cater to front-end, back-end, and mobile development.

6. **Typing** 

Java is a statically typed language, meaning that variable types are explicitly declared and checked at compile time. JavaScript is dynamically typed, where variable types are determined at runtime.

7. **Inheritance** 

Java supports class-based inheritance, where one class can inherit properties and methods from another class. JavaScript uses prototype-based inheritance, where objects can inherit properties and methods from other objects.

8. **Platform** 

Java is a platform-independent language, as Java code is compiled into bytecode that can run on any device with a JVM. JavaScript, however, is primarily used in web browsers, although it can also run on servers (Node.js) and mobile devices (React Native).

## Advantages & Disadvantages Of JavaScript

It helps in the reusability of code in more than one HTML file. It allows easy code readability. It is time-efficient as web browsers cache the external JS files which further reduces the page loading time.

It enables both web designers and coders to work with HTML and JS files parallelly and separately without facing any code conflicts. The length of the code is reduced as only we need to specify the location of the JS file.

The stealer may download the coder’s code using the URL of the JS file. if two JS files are dependent on one another then a failure in one file may affect the execution of the other dependent file. The web browser needs to make an additional HTTP request to get the JS code. 

A tiny to large change in the JS code may cause unexpected results in all its dependent files. We need to check each file that depends on the commonly created external JavaScript file. it is a few lines of code then better to implement the internal JavaScript code.

## JavaScript As A Dynamic Language

**Dynamic Typing** JavaScript is dynamically typed, meaning you don't have to explicitly declare the data type of a variable. The type of a variable is determined at runtime based on the value assigned to it.

**Late Binding** JavaScript uses late binding, also known as dynamic binding, for function calls and object properties. This means that the binding of a function or property to an object is not done until the moment of the actual call or access, allowing for flexible and dynamic behavior.

**Prototype-based Inheritance** JavaScript uses prototypes instead of classes for inheritance. Objects can inherit properties and methods from other objects dynamically during runtime, which is a key feature of dynamic languages.

**Adding and Removing Properties** You can add or remove properties from objects at runtime. This allows for dynamic object manipulation based on program requirements.

**Eval Function** JavaScript includes the eval function, which allows you to execute code stored in a string dynamically. While eval should be used with caution due to security risks, it demonstrates JavaScript's dynamic nature.

**Functions as First-class Citizens** In JavaScript, functions are treated as first-class citizens, meaning they can be assigned to variables, passed as arguments, and returned from other functions dynamically, allowing for dynamic behavior in function handling.

**Reflection** JavaScript provides reflection capabilities through built-in methods like Object.keys(), Object.getOwnPropertyNames(), and instanceof, which allow you to inspect and manipulate object properties dynamically.



