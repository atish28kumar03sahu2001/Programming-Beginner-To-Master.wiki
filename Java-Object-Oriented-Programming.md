# Object Oriented Programming

OOP is a programming paradigm that deals with the concept of objects to build programs and software applications. OOP such as programming allows a mode of modularizing programs by forming separate memory areas for data as well as functions that are used as objects for making copies of modules as per the requirement. OOP refers to languages that use objects in programming. The aim of Object-Oriented Programming aims to implement real-world problem-solving.

# Elements In OOP

1. Class
2. Object
3. Method
4. Abstraction
5. Inheritance
6. Encapsulation
7. Data Binding
8. Polymorphism
9. Delegation
10. Message Passing

## Class

A class is a collection of similar objects having common behavior and properties. A class is a user-defined datatype which is the collection of dissimilar data and functions, method a class is a template or framework using which objects are created for a single class, there can be any number of objects. Class is defined as a blueprint from an object. The description of several similar objects is also called a class. Classes are logical. A class is also defined as a new data type, a user-defined type that contains two things data members and methods.

```java
public class Person {
    public static void main(String[] args) {

    }
}
```

## Object

An object is the instance of a class. An object is a basic run-time entity in the object-oriented system. The object may represent a person, place, a bank account, or any items the program can handle. Objects of a class will have the same attributes and behavior that are defined in that class. the only difference between objects would be the value of attributes, which may vary. 

Objects in real life as well as programming can be physical, conceptual, or software. Objects have unique identities, states, and behaviors. Attributes define the data for an object. 

The response of an object when subjected to simulation is called its behavior. Behavior defines what can be done with the objects and may manipulate the attributes of an object. Behavior determines the way an object interacts with other objects.

```java
// Define a class with a constructor
public class Book {
    String title;

    // Constructor
    public Book(String title) {
        this.title = title;
    }

    // Method
    void showTitle() {
        System.out.println("Book Title: " + title);
    }

    // Main method to run the program
    public static void main(String[] args) {
        // Create an object of the Book class using the constructor
        Book myBook = new Book("Java Basics");
        
        // Call the method on the object
        myBook.showTitle();  // Output: Book Title: Java Basics
    }
}
```
## Method

It defines the ability of an object it is an entity through which an can object interact with the external environment. If the dog is an object then bark, eat, and run are methods of dog. It is similar to a function in any other programming language. None of the methods can be declared outside the class. all methods have a name that starts with a lowercase character.

```java
public class AdditionExample {

    // Method that returns the sum of two numbers
    int add(int a, int b) {
        return a + b;
    }

    public static void main(String[] args) {
        // Create an object of the AdditionExample class
        AdditionExample example = new AdditionExample();
        
        // Call the add method and store the result
        int result = example.add(5, 3);
        System.out.println("Sum: " + result);  // Output: Sum: 8
    }
}
```

### Constructor

Once we create an object we should perform initialization then only the object is in a position to respond properly.  Whenever we are creating an object some piece of the code will be executed automatically to perform the initialization of the object this piece of the code is nothing but a constructor. 

Hence the main purpose of the constructor is to perform initialization of an object.  To create an object we use the “new” operator but for initialization “constructor” is there. 

**_THE MAIN PURPOSE OF A CONSTRUCTOR IS TO PERFORM THE INITIALIZATION OF AN OBJECT BUT NOT TO CREATE OBJECT._**

```java
public class Person {
    String name;
    int age;

    // Constructor
    public Person(String name, int age) {
        this.name = name;
        this.age = age;
    }

    // Method to display information
    void displayInfo() {
        System.out.println("Name: " + name);
        System.out.println("Age: " + age);
    }

    public static void main(String[] args) {
        // Create an object of the Person class using the constructor
        Person person1 = new Person("Alice", 30);
        
        // Call the method on the object
        person1.displayInfo();  // Output: Name: Alice | Age: 30
    }
}
```

```java
// Parent class
class Vehicle {
    String type;

    // Constructor of the parent class
    public Vehicle(String type) {
        this.type = type;
    }

    // Method to display the type of vehicle
    void showType() {
        System.out.println("Vehicle Type: " + type);
    }
}

// Child class
class Car extends Vehicle {

    // Constructor of the child class
    public Car(String type) {
        super(type);  // Call the constructor of the parent class
    }

    // Method to display a car-specific message
    void honk() {
        System.out.println("The " + type + " car honks!");
    }
    
    public static void main(String[] args) {
        // Create an object of the Car class
        Car myCar = new Car("Sedan");

        // Call methods on the object
        myCar.showType();  // Output: Vehicle Type: Sedan
        myCar.honk();     // Output: The Sedan car honks!
    }
}
```

## Abstraction

It is the process of representing essential features without including the unnecessary in a single unit. Abstraction means displaying only essential information and hiding the details. Data abstraction refers to providing only essential information about the data to the outside world, hiding the background details or implementation. The objects that help to perform abstraction are encapsulated.

```java
// Abstract class
abstract class Animal {
    abstract void makeSound();
}

// Concrete class
class Dog extends Animal {
    @Override
    void makeSound() {
        System.out.println("The dog barks.");
    }
}

public class Main {
    public static void main(String[] args) {
        Animal myDog = new Dog();
        myDog.makeSound();  // Output: The dog barks.
    }
}
```

## Inheritance

It is the process in which a new class is created by inheriting of property and behavior of one or more existing classes. The existing class is known as the base class/parent class. The newly created class is known as derived class/child class/subclass. inheritance is the way to adapt the characteristics of one class into another class. 

When a class inherits another class it has all the properties of the base class and it adds some new properties of its own. Inheritance aids in reusability. When we create a class, it can be distributed to other programmers which they can use in their programs is called reusability. 

A programmer can use a base class with or without modifying it. He can derive a child class from a parent class and then add some additional features to his class.

### Types Of Inheritance

1. Single Inheritance

When a new class is created by inheriting the properties and behavior of only one existing class then it is known as a single inheritance mechanism.

```java
// Superclass
class Animal {
    void eat() {
        System.out.println("This animal eats food.");
    }
}

// Subclass
class Dog extends Animal {
    void bark() {
        System.out.println("The dog barks.");
    }
}

public class Main {
    public static void main(String[] args) {
        Dog myDog = new Dog();
        myDog.eat();  // Inherited method
        myDog.bark(); // Subclass method
    }
}
```

2. Multiple Inheritance

When a new class is created by inheriting the property and behavior of two or more existing classes then it is known as a multiple inheritance mechanism that is not supported by Java.

```java
// First interface
interface Animal {
    void eat();
}

// Second interface
interface Pet {
    void play();
}

// Class implementing both interfaces
class Dog implements Animal, Pet {
    public void eat() {
        System.out.println("The dog eats food.");
    }

    public void play() {
        System.out.println("The dog plays.");
    }
}

public class Main {
    public static void main(String[] args) {
        Dog myDog = new Dog();
        myDog.eat();  // Method from Animal
        myDog.play(); // Method from Pet
    }
}
```

3. Multi-Level Inheritance

When a new class is created or derived from another derived class then it is multilevel inheritance.

```java
// Base class
class Animal {
    void eat() {
        System.out.println("This animal eats food.");
    }
}

// Intermediate class
class Mammal extends Animal {
    void walk() {
        System.out.println("This mammal walks.");
    }
}

// Derived class
class Dog extends Mammal {
    void bark() {
        System.out.println("The dog barks.");
    }
}

public class Main {
    public static void main(String[] args) {
        Dog myDog = new Dog();
        myDog.eat();  // Inherited from Animal
        myDog.walk(); // Inherited from Mammal
        myDog.bark(); // Subclass method
    }
}

```

4. Hierarchical Inheritance

When classes are created or derived like tree structure then it is known as hierarchical inheritance mechanism.

```java
// Superclass
class Animal {
    void eat() {
        System.out.println("This animal eats food.");
    }
}

// Subclass 1
class Dog extends Animal {
    void bark() {
        System.out.println("The dog barks.");
    }
}

// Subclass 2
class Cat extends Animal {
    void meow() {
        System.out.println("The cat meows.");
    }
}

public class Main {
    public static void main(String[] args) {
        Dog myDog = new Dog();
        myDog.eat();  // Inherited method
        myDog.bark(); // Subclass method
        
        Cat myCat = new Cat();
        myCat.eat();  // Inherited method
        myCat.meow(); // Subclass method
    }
}
```

5. Hybrid Inheritance

When classes are created by applying more than one inheritance mechanism then it is known as the hybrid inheritance

```java
// Base interface
interface Animal {
    void eat();
}

// Another interface
interface Pet {
    void play();
}

// Class implementing multiple interfaces
class Dog implements Animal, Pet {
    public void eat() {
        System.out.println("The dog eats food.");
    }

    public void play() {
        System.out.println("The dog plays.");
    }
}

public class Main {
    public static void main(String[] args) {
        Dog myDog = new Dog();
        myDog.eat();  // Method from Animal
        myDog.play(); // Method from Pet
    }
}
```

6. Multipath Inheritance

When a new class is created from those classes which are having the same parent class then such an inheritance mechanism is known as multipath inheritance. `Diamond Problem`

```java
// Interface A
interface A {
    void method();
}

// Interface B extends A
interface B extends A {
    void method();
}

// Interface C extends A
interface C extends A {
    void method();
}

// Class D implements B and C
class D implements B, C {
    @Override
    public void method() {
        System.out.println("Method from A implemented in D.");
    }
}

public class Main {
    public static void main(String[] args) {
        D obj = new D();
        obj.method();  // Method from A
    }
}
```
## Encapsulation

It is the process of combining the data member and member function into a single unit. The process of binding the data procedures into objects to hide them from the outside world is called encapsulation. Encapsulation is also called data hiding. 

It provides to restrict anyone from directly altering the data. The data is hidden from the outside world and as a result, it is protected. The details that are not useful for other objects that should be hidden from them are called Encapsulation.

```java
// Person class with encapsulation
public class Person {
    // Private variables
    private String name;
    private int age;

    // Public getter for name
    public String getName() {
        return name;
    }

    // Public setter for name
    public void setName(String name) {
        this.name = name;
    }

    // Public getter for age
    public int getAge() {
        return age;
    }

    // Public setter for age
    public void setAge(int age) {
        if (age > 0) {  // Simple validation to ensure age is positive
            this.age = age;
        } else {
            System.out.println("Age must be positive.");
        }
    }
}

public class Main {
    public static void main(String[] args) {
        // Create a new Person object
        Person person = new Person();
        
        // Set values using setters
        person.setName("John Doe");
        person.setAge(30);
        
        // Get values using getters
        System.out.println("Name: " + person.getName());
        System.out.println("Age: " + person.getAge());
    }
}
```

## Dynamic Binding

It is the process of connecting one program to another that is to be executed in a replay to a call. When the type of the object is determined at compiled time(by the compiler), it is known as static binding. If there is any private, final, or static method in a class, there is static binding. When the type of the object is determined at compile time is known as static binding. When the type of the object is determined at run-time, it is known as dynamic binding.

The binding that can be resolved at compile time by the compiler is known as static or early binding. The binding of all the static, private, and final methods is done at compile-time. In Dynamic binding compiler doesn’t decide the method to be called. Overriding is a perfect example of dynamic binding. In overriding both parent and child classes have the same method.

```java
// Base class or interface
interface Notification {
    void notifyUser();
}

// Subclass EmailNotification
class EmailNotification implements Notification {
    @Override
    public void notifyUser() {
        System.out.println("Sending an email notification.");
    }
}

// Subclass SMSNotification
class SMSNotification implements Notification {
    @Override
    public void notifyUser() {
        System.out.println("Sending an SMS notification.");
    }
}

public class Main {
    public static void main(String[] args) {
        Notification notification;

        // Dynamic binding
        notification = new EmailNotification();
        notification.notifyUser();  // Outputs: Sending an email notification.

        notification = new SMSNotification();
        notification.notifyUser();  // Outputs: Sending an SMS notification.
    }
}
```

### Static Binding

It takes place at compile time which is referred to as early binding. It Uses overloading more precisely the operator overloading method. It takes place using normal functions. Real objects never use static binding.

```java
class StaticBindingExample {
    // Overloaded methods
    void display(int num) {
        System.out.println("Displaying integer: " + num);
    }

    void display(String str) {
        System.out.println("Displaying string: " + str);
    }

    public static void main(String[] args) {
        StaticBindingExample example = new StaticBindingExample();
        example.display(10);    // Calls display(int num)
        example.display("Java");  // Calls display(String str)
    }
}
```

### Dynamic Binding

It takes place at runtime so it is referred to as late binding. it uses overriding methods. it takes place using virtual functions. Real objects use dynamic binding.

```java
class Animal {
    // Method to be overridden
    void makeSound() {
        System.out.println("Some generic animal sound");
    }
}

class Dog extends Animal {
    // Overriding method
    @Override
    void makeSound() {
        System.out.println("Woof Woof");
    }
}

class Cat extends Animal {
    // Overriding method
    @Override
    void makeSound() {
        System.out.println("Meow Meow");
    }
}

public class Main {
    public static void main(String[] args) {
        Animal animal;

        // Dynamic Binding
        animal = new Dog();
        animal.makeSound();  // Calls Dog's makeSound() method, outputs: Woof Woof

        animal = new Cat();
        animal.makeSound();  // Calls Cat's makeSound() method, outputs: Meow Meow
    }
}
```

## Polymorphism

The word polymorphism comes from the words poly (many) and morphos(forms). Polymorphism is the process and mechanism in which the same entity behaves differently in different situations. The (+) operator in Java is however an exception as it can be used for the addition of two integers as well as a concatenation of two Strings or an integer with a String.

### STATIC POLYMORPHISM /COMPILE-TIME/EARLY BINDING

When polymorphism is achieved during compile-time then it is known as static polymorphism. Example: function overloading, operator overloading, constructor overloading.

```java
class Calculator {
    // Method for adding integers
    int add(int a, int b) {
        return a + b;
    }

    // Overloaded method for adding doubles
    double add(double a, double b) {
        return a + b;
    }

    public static void main(String[] args) {
        Calculator calc = new Calculator();
        System.out.println(calc.add(5, 10));         // Calls add(int a, int b)
        System.out.println(calc.add(5.5, 10.5));     // Calls add(double a, double b)
    }
}
```

### DYNAMIC POLYMORPHISM/RUN-TIME/LATE BINDING

When polymorphism is achieved during run-time & execution time then it is known as dynamic polymorphism. Example: function overriding. 

```java
class Bird {
    void fly() {
        System.out.println("Bird flies");
    }
}

class Sparrow extends Bird {
    @Override
    void fly() {
        System.out.println("Sparrow flies");
    }
}

class Eagle extends Bird {
    @Override
    void fly() {
        System.out.println("Eagle soars");
    }
}

public class Main {
    public static void main(String[] args) {
        Bird b;

        b = new Sparrow();
        b.fly();  // Sparrow's fly()

        b = new Eagle();
        b.fly();  // Eagle's fly()
    }
}
```

## Delegation

When the object of one class will act as the data member[variable] in another class then such composition of the object is delegation. Delegation is simply passing a duty off to someone/something else. Delegation can be an alternative to inheritance.

```java
// Printer class responsible for printing
class Printer {
    void print(String text) {
        System.out.println("Printing: " + text);
    }
}

// Document class that delegates the printing task to the Printer class
class Document {
    private Printer printer;  // Composition: The document has a Printer

    // Constructor to initialize Printer object
    public Document() {
        this.printer = new Printer();
    }

    // Method to print the document
    void printDocument(String text) {
        printer.print(text);  // Delegates the task to Printer's print() method
    }
}

// Main class to test the delegation
public class Main {
    public static void main(String[] args) {
        Document doc = new Document();
        doc.printDocument("Hello, World!");  // Calls Document's printDocument() method, which delegates to Printer's print() method
    }
}
``` 

Delegation means that you use an object of another class as an instance variable, and forward messages to the instance. Delegation can be viewed as a relationship between objects where one object forwards certain method calls to another object, called its delegate.

## Message Passing

The communication between the objects is referred to as message passing. Message passing in Java is like sending an object i.e. message from one thread to another thread. It is used when threads do not have shared memory and are unable to share monitor semaphores or any other shared variables to communicate.

```java
// Student class that receives messages from the Teacher
class Student {
    // Method that receives a message from the Teacher
    void receiveMessage(String message) {
        System.out.println("Student received message: " + message);
    }
}

// Teacher class that sends a message to Student
class Teacher {
    private Student student;  // Reference to a Student object

    // Constructor to initialize Student object
    public Teacher(Student student) {
        this.student = student;
    }

    // Method to send a message to Student
    void sendMessage(String message) {
        student.receiveMessage(message);  // Passing the message to Student
    }
}

// Main class to test message passing
public class Main {
    public static void main(String[] args) {
        Student student = new Student();  // Create a Student object
        Teacher teacher = new Teacher(student);  // Create a Teacher object with Student reference
        teacher.sendMessage("Please start your homework.");  // Teacher sends a message to Student
    }
}
```