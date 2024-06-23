## Object-Oriented Programming

OOP is a programming paradigm that deals with the concept of objects to build programs and software applications. OOP such as programming allows a mode of modularizing programs by forming separate memory areas for data as well as functions that are used as objects for making copies of modules as per the requirement. OOP refers to languages that use objects in programming. The aim of Object Oriented Programming aims to implement real-world problem-solving.

### Elements In OOP

1. Class

2. Object

3. Method

4. Data Binding

5. Encapsulation

6. Polymorphism

7. Abstraction

8. Inheritance

9. Delegation

10. Message Passing

### Class

A class is a collection of similar objects having common behavior and properties. A class is a user-defined datatype which is the collection of dissimilar of data and functions, method a class is a template or framework using which objects are created for a single class, there can be any number of objects. 

Class is defined as a blueprint from an object. The description of several similar objects is also called a class. Classes are logical. A class is also defined as a new data type, a user-defined type that contains two things data members and methods.

### Object

An object is the instance of a class. An object is a basic run-time entity in the object-oriented system. The object may represent a person, place, a bank account, or any items the program can handle. Objects of a class will have the same attributes and behavior that are defined in that class. 

The only difference between objects would be the value of attributes, which may vary. Objects in real life as well as programming can be physical, conceptual, or software. Objects have unique identities, states, and behaviors. Attributes define the data for an object. 

The response of an object when subjected to simulation is called its behavior. Behavior defines what can be done with the objects and may manipulate the attributes of an object. Behavior actually determines the way an object interacts with other objects.

### Method

It defines the ability of an object it is an entity through which an can object interact with the external environment. If the dog is an object then bark, eat, and run are methods of dog. It is similar to a function in any other programming language. None of the methods can be declared outside the class. all methods have a name that starts with a lowercase character.

### Abstraction

It is the process of representing essential features without including the unnecessary in a single unit. Abstraction means displaying only essential information and hiding the details. Data abstraction refers to providing only essential information about the data to the outside world, hiding the background details or implementation. The objects that help to perform abstraction are encapsulated.

### Inheritance

It is the process in which a new class is created by inheriting of property and behavior of one or more existing classes. The existing class is known as the base class/parent class. The newly created class is known as the derived class/child class/sub-class. 

Inheritance is the way to adapt the characteristics of one class into another class. When a class inherits another class it has all the properties of the base class and it adds some new properties of its own. Inheritance aids in reusability. 

When we create a class, it can be distributed to other programmers which they can use in their programs is called reusability. A programmer can use a base class with or without modifying it. He can derive a child class from a parent class and then add some additional features to his class.

### Encapsulation

It is the process of combining the data member and member function into a single unit. The process of binding the data procedures into objects to hide them from the outside world is called encapsulation. Encapsulation is also called data hiding. It provides to restrict anyone from directly altering the data. The data is hidden from the outside world and as a result, it is protected. The details that are not useful for other objects that should be hidden from them are called Encapsulation.

### Data Binding

It is the process of connecting one program to another that is to be executed in a replay to a call. When the type of the object is determined at compiled time(by the compiler), it is known as static binding. If there is any private, final, or static method in a class, there is static binding. When the type of the object is determined at compile time is known as static binding. When the type of the object is determined at run-time, it is known as dynamic binding.

The binding that can be resolved at compile time by the compiler is known as static or early binding. The binding of all the static, private, and final methods is done at compile-time. In Dynamic binding compiler doesn’t decide the method to be called. Overriding is a perfect example of dynamic binding. In overriding both parent and child classes have the same method.

1. **Static Binding** It takes place at compile time which is referred to as early binding. It uses overloading more precisely the operator overloading method. it takes place using normal function. real objects never use static binding.

2. **Dynamic Binding** It takes place at runtime so it is referred to as late binding. It uses overriding methods. It takes place using virtual functions. Real objects use dynamic binding.

### Polymorphism

The word polymorphism comes from the words poly (many) and morphos(forms). Polymorphism is the process and mechanism in which the same entity behaves differently in different situations. The (+) operator in Java is however an exception as it can be used for the addition of two integers as well as a concatenation of two Strings or an integer with a String.

1. **Static Polymorphism / Compile-Time / Early Binding** When polymorphism is achieved during compile-time then it is known as static polymorphism. Example: function overloading, operator overloading, constructor overloading.

2. **Dynamic Polymorphism / Run-Time / Late Binding** When polymorphism is achieved during run-time & execution time then it is known as dynamic polymorphism. Example: function overriding.

### Delegation

When the object of one class will act as the data member[variable] in another class then such composition of the object is delegation. Delegation is simply passing a duty off to someone/something else. Delegation can be an alternative to inheritance. Delegation means that you use an object of another class as an instance variable, and forward messages to the instance. Delegation can be viewed as a relationship between objects where one object forwards certain method calls to another object, called its delegate.

### Message Passing

The communication between the objects is referred to as message passing. Message passing in Java is like sending an object i.e. message from one thread to another thread. It is used when threads do not have shared memory and are unable to share monitor semaphores or any other shared variables to communicate.

## Object-Oriented Programming With JavaScript

### JavaScript Classes [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/9e33f20b9572a30afe092c5a0281728aa519d644/OOPS%20JS/OOP1.js)

In JS classes are a special type of function. We can define the class just like function declarations and function expressions. The JavaScript class contains various class members within a body including methods or constructors. The class is executed in strict mode. So the code containing the silent error or mistake throws an error. The class contains two components: [class declaration] [class expressions]

### Class Declaration [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/9e33f20b9572a30afe092c5a0281728aa519d644/OOPS%20JS/OOP2.js)

A class can be defined by using a class declaration. A class keyword is used to declare a class with any particular name. according to JavaScript naming conventions. The name of the class always starts with an uppercase letter.

### Class Expression [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/9e33f20b9572a30afe092c5a0281728aa519d644/OOPS%20JS/OOP3.js)

Another way to define a class is by using a class expression. Here it is not mandatory to assign the name of the class so, the class expression can be named or unnamed the class expression allows us to fetch the class name however this will not be possible with class declaration.

### JavaScript OOP Objects [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/9e33f20b9572a30afe092c5a0281728aa519d644/OOPS%20JS/OOP4.js)

An object is the instance of a class. An object is a basic run-time entity in the object-oriented system. The object may represent a person, place, a bank account, or any items the program can handle. Objects of a class will have the same attributes and behavior that are defined in that class. 

### JavaScript Objects [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/9e33f20b9572a30afe092c5a0281728aa519d644/OOPS%20JS/OOP5.js)

A JS object can entity having state and behavior JavaScript is an object-based language. everything is an object in JavaScript. JavaScript is template-based not class-based here we don’t create a class to get the object but we directly create objects. There are 3 ways to create objects [By Object Literal] [By Creating an Instance Of an Object Directly] [By Using an Object Constructor]

JS is an Object-based language. Everything is an Object in JavaScript. JS is template-based based not class-based. Here we don’t create a class to get the object, but we directly create Objects. There are 3 ways to create Objects.

1. Object Literal

2. Instance Of Object

3. Object Constructor

### JavaScript Object Method [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/9e33f20b9572a30afe092c5a0281728aa519d644/OOPS%20JS/OOP6.js) [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/9e33f20b9572a30afe092c5a0281728aa519d644/OOPS%20JS/OOP7.js) [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/9e33f20b9572a30afe092c5a0281728aa519d644/OOPS%20JS/OOP8.js) [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/9e33f20b9572a30afe092c5a0281728aa519d644/OOPS%20JS/OOP9.js)

1. Object.assign() This method is used to copy enumerable and own properties from a source object to a target object.

2. Object.create() This method is used to create a new object with the specified prototype object and properties.

3. Object.defineProperty() This method is used to describe some behavioral attributes of the property.

4. Object.defineProperties() This method is used to create or configure multiple object properties.

5. Object.entries() This method returns an array with arrays of the key-value pairs.

6. Object.freeze() This method prevents existing properties from being removed.

7. Object.getOwnPropertyDescriptor() This method returns a property descriptor for the specified property of the specified object

8. Object.getOwnPropertyDescriptors() This method returns all own property descriptors of a given object.

9. Object.getOwnPropertyNames() This method returns an array of all properties found.

10. Object.getOwnPropertySymbols() This method returns an array of its symbol key properties.

11. Object.getPrototypeOf() This method returns the prototype of the specified object.

12. Object.is() This method determines whether two values are the same value.

13. Object.isExtensible() This method determines if an Object is extensible.

14. Object.isFrozen() This method determines if an object was frozen.

15. Object.isSealed() This method determines if an object is sealed.

16. Object.keys() This method returns an array of a given object's property names.

17. Object.preventExtensions() This method is used to prevent any extensions of an object.

18. Object.setPrototypeOf() This method sets the prototype of a specified object to another Object.

19. Object.seal() This method prevents adding new properties and marks all existing properties as non-configurable.

20. Object.values() This method returns an array of values.

### JavaScript Prototype Object [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/9e33f20b9572a30afe092c5a0281728aa519d644/OOPS%20JS/OOP10.js)

In js a prototype-based language that facilitates thte objects to acquire properties and features from one another here each object contains a prototype object. `classname.prototype.methodName`

In js each object contains a prototype object that acquires properties and methods from it. Again an objects prototype object may contain a prototype object that also acquires properties and methods and so on it it can be seen as prototype chaining.

### Constructor In OOPS JS [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/a8a893966a967a92dd6e0070f4116247172d8613/OOPS%20JS/OOP11.js)

A JS Constructor method is a special type of method that is used to initialize and create an Object. it is called when memory is allocated for an Object. The constructor keyword is used to declare a constructor method. The class can contain one constructor method only. JS allows us to use parent class constructor through the super keyword.

### Super Keyword [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/a8a893966a967a92dd6e0070f4116247172d8613/OOPS%20JS/OOP12.js)

The super keyword in JavaScript is used to call the constructor of a parent class and to access its methods. This is particularly useful when working with inheritance, allowing a subclass to leverage and extend the functionality of its superclass.

When a class extends another class, the super keyword is used to call the constructor of the parent class. This is necessary to properly initialize the properties inherited from the parent class. The super keyword can also be used to call methods of the parent class from the subclass.

1. In Constructors: When you extend a class, you must call super() in the constructor of the subclass before you can use this.

2. In Methods: You can use super.methodName() to call a method defined in the parent class.

### Public Keyword In OOP [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/b1b63902b00742c89ca2e533a47ecb90286586ab/OOPS%20JS/OOP13.js)

Public properties and methods are accessible from anywhere. They are part of the object's interface and can be accessed and modified outside the class.

Accessible from outside the class. Can be modified by external code. Defined without any special prefix. Accessible from anywhere. Part of the object's public interface. No special prefix is needed.

### Private Keyword In OOP [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/b1b63902b00742c89ca2e533a47ecb90286586ab/OOPS%20JS/OOP14.js)

Private properties and methods are only accessible within the class they are defined. They are used to encapsulate data and hide implementation details from the outside world. In JavaScript, private members are declared using the # prefix.

Not accessible from outside the class. Cannot be modified directly by external code. Defined with a # prefix. Only accessible within the class. Encapsulate data and hide implementation details. Defined with a # prefix.

### Static Keyword In OOP [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/b1b63902b00742c89ca2e533a47ecb90286586ab/OOPS%20JS/OOP15.js)

Static properties and methods are not tied to instances of the class. Instead, they belong to the class itself and are accessed on the class rather than on instances of the class. They are useful for utility functions that are related to the class but do not operate on instance data.

Accessible on the class itself, not on instances. Defined using the static keyword. Useful for defining utility or helper functions. Belong to the class itself, not instances. Accessed on the class. Defined using the static keyword.

### Encapsulation In JS OOP [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/066651c1c009d3ad04b4f53e4e817cf29d183d5b/OOPS%20JS/OOP16.js)

Encapsulation is one of the core concepts in Object-Oriented Programming (OOP). It refers to the bundling of data (attributes) and methods (functions) that operate on the data into a single unit or class, and restricting direct access to some of the object's components, which can prevent the accidental modification of data. In JavaScript, encapsulation can be achieved using several techniques, including closures and classes.

The js Encapsulation is a process of binding the data with the functions acting on the data. it allows us to control the data and validate to achieve encapsulation in JavaScript. Use the var keyword to make data members private. Use setter methods to set the data and getter methods to get the data. the encapsulation allows us to handle an object using the following properties.

JavaScript classes, introduced in ES6, provide a more structured way to achieve encapsulation. You can use the class syntax and private fields to encapsulate data.

### Benefits Of Encapsulation

1. **Improved Maintainability:** By restricting access to certain parts of an object, encapsulation makes it easier to modify and maintain code without affecting other parts of the program.

2. **Increased Security:** Encapsulation hides the internal state of an object from the outside world, protecting it from unintended or harmful modifications.

3. **Enhanced Reusability:** Encapsulated code can be reused more easily since it isolates functionality within self-contained units.

4. **Clearer Structure:** Encapsulation helps to clearly define the boundaries and responsibilities of different parts of a program, making the codebase easier to understand and manage.

### Method Overloading [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/066651c1c009d3ad04b4f53e4e817cf29d183d5b/OOPS%20JS/OOP17.js)

Method overloading refers to the ability to define multiple methods with the same name but different parameters within the same scope. While JavaScript does not support method overloading natively like some other languages (e.g., Java), you can simulate it using a combination of default parameters, the arguments object, or rest parameters.

### Method Overriding [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/066651c1c009d3ad04b4f53e4e817cf29d183d5b/OOPS%20JS/OOP18.js)

Method overriding allows a subclass to provide a specific implementation for a method that is already defined in its superclass. The overridden method in the subclass should have the same name and parameters as the method in the superclass.

**_In JavaScript, true method overloading (as seen in languages like Java or C++) is not directly supported. JavaScript functions do not natively support multiple signatures. However, you can achieve a similar effect by using techniques like checking the number and types of arguments within a single function. Here's a detailed explanation of how to simulate method overloading in JavaScript._**

### Difference Between Method Overloading & Overriding

**Method Overloading**

1. Involves multiple methods with the same name but different parameters. Achieved within the same class.

2. Not natively supported in JavaScript; can be simulated using default parameters, the arguments object, or rest parameters.

**Method Overriding**

1. Involves redefining a method in a subclass that is already defined in its superclass. Natively supported in JavaScript using class inheritance.

2. Provides specific implementation for a method in a subclass, enhancing or modifying the behavior of the superclass method.

### JavaScript Inheritance [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/066651c1c009d3ad04b4f53e4e817cf29d183d5b/OOPS%20JS/OOP19.js)

The js inheritance is a mechanism that allows us to create new classes based on already existing classes. It provides flexibility to the child class to reuse the methods and variables of the parent class. the javascript extends keyword is used to create a child class based on a parent class. it facilitates the child class to acquire all the properties and behavior of its parent class.

**Key Points**

It maintains an IS-A relationship. The extends keyword is used in class expressions or class declarations. Using extends keywords we can acquire all the properties and behavior of the inbuilt object as well as custom classes. We can also use a prototype-based approach to achieve inheritance.

### Polymorphism In OOP [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/066651c1c009d3ad04b4f53e4e817cf29d183d5b/OOPS%20JS/OOP20.js)

Polymorphism is a core concept of an object-oriented paradigm that provides a way to perform a single action in different forms it provides an ability to call the same method on different javascript objects as js is not a type-safe language we can pass any type of data members with the methods.

### JavaScript Abstraction [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/066651c1c009d3ad04b4f53e4e817cf29d183d5b/OOPS%20JS/OOP21.js)

An abstraction is a way of hiding the implementation details and showing only the functionality to the users. In other words. It ignores the irrelevant details and shows only the required ones. We cannot create an instance of an abstract class it reduces the duplication of code.

