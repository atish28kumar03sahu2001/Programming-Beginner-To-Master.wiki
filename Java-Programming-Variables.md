## Variables In Java

It is a symbolic name that refers to a memory location used to store values that can change during the execution of the program.

**Examples**

int A = 10;

int = Data Types

A = Variable name/identifier

10 = value of the variable

### Identifier

Identifiers are names assigned to variables, constants, methods, classes, packages, and interfaces. The first character of an identifier must be a letter and underscore(_), or a dollar sign$. 
The subsequent characters can be a letter, an underscore, a dollar sign, or a digit. The white space is not allowed within identifiers. Identifiers are case-sensitive. “Total” and “total” are different identifiers. **Example: Myjava, $amount, _cosplay, total_amont**

## Types Of Variable

Based on the type of value represented by a variable all variables are divided into two types `Primitive Variable, Reference Variable`.

**Primitive Variable** is a type of variable that can be used to represent primitive values. Example: int a  = 10 ;

**Reference Variable** is a variable type that can be used to refer to objects.
Example: student s = new student(); s = object

### Based on the position of declaration and behavior all variables are divided into 3 types

1. Instance Variable
2. Static Variable
3. Local Variable
4. Reference Variable

## Instance Variable [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/25f79e71e97c76fba96074dea8fe342975db7d11/Java/Java17.java)

If the value of a variable is varied from object to object, such variables are called instance variables.  A separate copy of the instance variable will be created for every object. 

Instance variables should be declared within the class directly but outside of any method, constructor, or block. The instance variable will be created at the time of object creation and destroyed at the time of object destruction hence the scope of the instance variable is the same as the scope of the object. 

The instance variable will be stored in heap memory as a part of the object. We can’t access instance variables directly from static area but we can access by using object reference but we can access instance variable directly from instance area. 

For instance, variable JVM will provide default values and we are not required to initialize explicitly. Instance variable is also known as object level variable or attributes.

## Static Variable [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/25f79e71e97c76fba96074dea8fe342975db7d11/Java/Java18.java)

If the value of a variable is not varied from object to object then it is not recommended to declare a variable as an instance variable we have to declare such type of variable at the class level by using a static modifier.

In the case of instance variables for every object a separate copy will be created but in the case of static variables, a single copy will be created at the class level and shared by every object of the class.

Static variables should be declared within the class directly but outside of any block, method, or constructor.

The static variable will be created at the time of class loading and destroyed at the time of class unloading hence scope of the static variable is the same as the scope of the (.class) file.

The static variable will be stored in the method area. We can access static variables either by object reference or by class name but recommended to use a class name within the same class it is not required to use a class name and we can access it directly.

We can access static variables directly from both instance and static areas. For static variables, JVM will provide default values and we are not required to perform initialization explicitly for static variables also known as class-level variables or fields.

## Local Variable [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/25f79e71e97c76fba96074dea8fe342975db7d11/Java/Java19.java)

To meet the temporary requirements of a programmer we can declare variables inside a method block or constructor. Such types of variables are called local variables. 

There are numerous other names are there like temporary variable/automatic variable. A local variable is stored inside a stack memory area.

Local variable will be created while executing the block in which we declared it, once block execution is completed the local variable is also destroyed. Hence the scope of the local variable is the block in which we declared it.

For local variables JVM won’t provide default values, compulsory we perform initialization explicitly. Before using that variable that is if we not using then it is not required to perform initialization.

**_It is not recommended to perform initialization for local variables inside logical blocks. Because there is no guarantee for the execution of these blocks always at runtime. It is highly recommended to perform initialization for local variables at the time of declaration at least with default values._**

**_The only applicable modifier for the local variable is final. If you try to apply any other modifier then we get a compile-time error._**

**_If you are not declaring with any modifier then by default it is the default modifier but this is applicable for only instance variables and static variables not for local variables._**

**_For instance variable and static variable JVM will provide default values and we are not required to perform initialization explicitly. For local variables, JVM could not provide default values compulsory we perform initialization explicitly before using the variable._**

**_Instance and static variables can be accessed by multiple threads simultaneously and hence these are not thread-safe. In the case of local variables for every thread, a separate copy will created and hence local variable is thread-safe._**

**_Once we create an array every array element by default is initialized with default values irrespective of whether it is instance static or local variable._**

## Reference Variable [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/25f79e71e97c76fba96074dea8fe342975db7d11/Java/Java20.java)

If you create a reference variable within the method then you should have to use only within that created method. Any reference variable created within the method is called a local reference variable. 

Every reference variable that we will create holds the memory address of an object and will have data type as the class name. if you create any reference within the method the scope of that reference is only within the method. 

If you try to access the local reference variable outside the area where you created then you will get a compilation error.

If you create any reference variable within the class but outside all the methods using static keywords then they are called static reference variables.

Once you create a static reference variable at the class level you can use that reference variable throughout the class in both static and instance areas. We do need to create an object multiple times to access instances, and members of the class, within a static area.

## Difference Between Instance Variable, Local Variable, Static Variable, Reference Variable

In Java, variables can be classified based on their scope, lifetime, and the way they are accessed. Here's a detailed explanation of local variables, static variables, instance variables, and reference variables

### Local Variable

1. Definition: A local variable is declared within a `method, constructor, or block`.

2. Scope: The scope of a local variable is limited to the block in which it is declared.

3. Lifetime: Local variables are created when the block is entered and destroyed when the block is exited.

4. Access: They can only be accessed within the `method, constructor, or block` where they are declared.

5. Initialization: Local variables must be initialized before use.

### Static Variable

1. Definition: A static variable is declared using the static keyword within a class but outside any method, constructor, or block.

2. Scope: The scope is the entire class, and it can be accessed from any method within the class.

3. Lifetime: Static variables are created when the class is loaded into memory and destroyed when the class is unloaded.

4. Access: They can be accessed using the class name `(e.g., ClassName.staticVar)` and through objects of the class.

5. Initialization: They are initialized once at the start of the execution, and they retain their value between different instances of the class.

### Instance Variable

1. Definition: An instance variable is declared in a class but outside any method, constructor, or block.

2. Scope: The scope of an instance variable is the entire class, but it is tied to a specific instance of the class.

3. Lifetime: Instance variables are created when an object is instantiated and destroyed when the object is destroyed.

4. Access: They can be accessed using the object reference `(e.g., objectName.instanceVar)`.

5. Initialization: Instance variables are initialized to default values if not explicitly initialized.

### Reference Variable

1. Definition: A reference variable is used to reference an object. It stores the address of the object in memory.

2. Scope: The scope of a reference variable depends on where it is declared—if declared within a method, it is a local reference; if declared at the class level, it can be an instance or static reference.

3. Lifetime: The lifetime of a reference variable depends on its scope.
Access: Reference variables are used to access the methods and fields of the object they refer to.

4. Initialization: Reference variables must be assigned an object or set to null.

**_Local variables are used within methods and blocks, with a short lifetime and limited scope._**

**_Static variables belong to the class and are shared among all instances of the class, with a long lifetime (class-level)._**

**_Instance variables belong to instances of the class, with a scope tied to the lifetime of the object._**

**_Reference variables hold the reference (address) to objects and can be used to access object members._**