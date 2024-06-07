## Never Type In TypeScript [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/92d15a217ceebf328768405b03f3427e178c797d/TypeScript/src/Tscript6.ts)

The never type in TypeScript represents values that never occur. It's often used to indicate that a function never returns (e.g., it throws an exception or terminates the program).

## Readonly In TypeScript

In TypeScript, the readonly modifier is used to mark properties of an object as immutable, meaning that once a value is assigned to them, it cannot be changed. This is useful for defining immutable data structures and ensuring that certain properties are not modified after their initial assignment, helping to prevent bugs and maintain the integrity of the data.

## Getter & Setter In TypeScript [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/92d15a217ceebf328768405b03f3427e178c797d/TypeScript/src/Tscript8.ts)

Getters and setters in TypeScript allow you to control access to an object's properties. They are special methods that provide a way to get or set the value of a private or protected property. Getters are used to return the value of a property, while setters are used to set the value of a property. This encapsulation helps in adding extra logic when getting or setting a property value.

### Getter 

Defined using the get keyword. Used to retrieve the value of a property. Can include additional logic when the value is accessed.

### Setter

Defined using the set keyword. Used to update the value of a property. Can include validation or other logic when the value is set.

### Benefits Of Getter & Setter

Encapsulates the internal state of an object, providing a controlled way to access and modify properties. Allows adding validation logic to ensure that only valid data is assigned to properties.

Enables the execution of additional logic when getting or setting properties, such as logging, calculations, or transformations. Improves code readability and maintainability by clearly defining how properties can be accessed and modified.