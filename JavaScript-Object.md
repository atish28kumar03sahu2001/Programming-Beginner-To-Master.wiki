## Object In JavaScript

In JavaScript, an object is a collection of properties, where a key-value pair defines each property. Objects are a fundamental part of JavaScript and store various types of data and more complex entities. They can be created using object literals, the Object constructor, or through classes (introduced in ES6). In JavaScript, several built-in types are objects, as they are collections of properties and methods. Example: Arrays, Functions, Dates, Regular Expressions, Math, JSON, Erros, Map, Set, WeakMap, WeakSet.

## Object & Prototype In JavaScript

An object is a collection of properties, and a property is an association between a name (or key) and a value. A property's value can be a function, in which case the property is known as a method. Properties are the values associated with a JavaScript object. A JavaScript object is a collection of unordered properties. Properties can usually be changed, added, and deleted, but some are readonly.

### Different Types Of Concepts Inside Object

1. Create & Display Object [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/3b01d396eecc87f9898f00fd316911fddc6e9dac/OOPS%20JS/OBJ1.js)

2. Access Element From An Object [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/3b01d396eecc87f9898f00fd316911fddc6e9dac/OOPS%20JS/OBJ2.js)

3. Add, Update, Delete, Check Of An Object Element [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/3b01d396eecc87f9898f00fd316911fddc6e9dac/OOPS%20JS/OBJ3.js)

4. Object Methods [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/3b01d396eecc87f9898f00fd316911fddc6e9dac/OOPS%20JS/OBJ4.js)

5. Getters & Setters For Object [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/044f1de2a8207f67ce9b3cf9b305848bdb7cff59/OOPS%20JS/OBJ5.js)

### Object Constructor [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/044f1de2a8207f67ce9b3cf9b305848bdb7cff59/OOPS%20JS/OBJ6.js)

In JavaScript, an object constructor is a special function used to create and initialize objects. When called with the new keyword, the constructor function creates a new object, sets its prototype to the constructor's prototype property, and executes the constructor function code, initializing the object.

**Important Points**

1. this Keyword: Inside a constructor function, this refers to the new object being created.

2. Prototype: Methods and properties added to the constructor's prototype are shared among all instances created with that constructor.

3. new Keyword: The new keyword does the following:

   1. Creates a new empty object.
   2. Sets the prototype of the new object to the constructor's prototype.
   3. Binds this to the new object inside the constructor function.
   4. Returns the new object unless the constructor explicitly returns another object.

Custom Object Constructor VS Object Literals [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/044f1de2a8207f67ce9b3cf9b305848bdb7cff59/OOPS%20JS/OBJ7.js)

Using an object constructor is useful when you need to create multiple similar objects with shared methods, as opposed to using object literals which are more suited for single-use objects. Using constructors and prototypes helps create more efficient and organized code, especially when dealing with multiple objects of the same type.

## JavaScript Prototype Object [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/2f85c1450f55d1bb88d76390a5d62e3e5f7b1492/OOPS%20JS/OBJ8.js)

In JS a prototype-based language that facilitates the objects to acquire properties and features from one another here each object contains a prototype object. `classname.prototype.methodName`
In js, each object contains a prototype object that acquires properties and methods from it. Again an object's prototype object may contain a prototype object that also acquires properties and methods and so on it can be seen as prototype chaining.

### Nested Object [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/2f85c1450f55d1bb88d76390a5d62e3e5f7b1492/OOPS%20JS/OBJ9.js)

In JavaScript, a nested object is an object that contains another object as one of its properties. This structure allows you to model complex data with multiple levels of objects, enabling the representation of hierarchical relationships.

### Object Destructuring [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/2f85c1450f55d1bb88d76390a5d62e3e5f7b1492/OOPS%20JS/OBJ10.js)

Object destructuring in JavaScript is a convenient way to extract properties from objects and assign them to variables. This feature, introduced in ECMAScript 6 (ES6), allows you to unpack values from objects into distinct variables using a syntax that mirrors the structure of the object.

## Prototype In JavaScript

In JavaScript, the prototype is a fundamental concept used for inheritance and creating objects. Every JavaScript function has a prototype property, which is an object that allows you to add properties and methods to the function. This prototype object is shared among all instances of the function, enabling inheritance.

### Function Prototype Property [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/0574c1b2d973120f7d533fe75093709203f5c4fc/OOPS%20JS/OBJ11.js)

1. Every function in JavaScript has a prototype property.

2. This property is used to attach methods and properties that will be inherited by all instances of the function.

### Object Prototype [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/0574c1b2d973120f7d533fe75093709203f5c4fc/OOPS%20JS/OBJ12.js)

1. Each object in JavaScript has an internal property called `[[Prototype]]` (or `__proto__` in some environments) that points to the prototype object of its constructor function.

2. This is the mechanism that allows objects to inherit properties and methods from their constructor's prototype.

### Prototype Chain [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/0574c1b2d973120f7d533fe75093709203f5c4fc/OOPS%20JS/OBJ13.js)

When you access a property or method on an object, JavaScript will first look for that property or method on the object itself. If it doesn't find it, it will look up the prototype chain to see if it's defined on the prototype. This chain continues until it reaches the top-level `Object.prototype`.

### Advantages Of Using Prototype

1. Memory Efficiency

   * Methods defined on the prototype are shared among all instances, saving memory compared to defining methods within the constructor.

2. Inheritance

    * Prototypes provide a mechanism for inheritance in JavaScript, allowing you to create complex hierarchies and reuse code effectively.