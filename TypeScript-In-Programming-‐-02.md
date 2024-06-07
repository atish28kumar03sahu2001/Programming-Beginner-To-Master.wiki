## Different Types Of Types In TypeScript [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/a7962b6e7d7e49fe97bae89a74b9b165c2bc0326/TypeScript/src/Tscript1.ts)

`number` is used to use only numerical type numbers. Syntax `let variable_name:number = 123456;` or `let variable_name = <number>789012;`.

`string` is used to use only the sequence of character type data. Syntax `let variable_name:string = "abcd";` or `let variable_name = <string>"MAKS VOID";`.

`boolean` is used to use only the true and false values. Syntax `let variable_name:boolean = true;` or `let variable_name = <boolean>false;`.

`any` is used to use any type of data type in typescript but it's illogical to use `any` in typescript. Syntax `let a: any = 12;` or `let b = "string";`.

`union(|)` is used to use multiple data types for a single variable. Syntax `let a: string | number = "mop";` or `let b = <string|number|boolean> 25;`

`intersection()` intersection type in TypeScript combines multiple types into one. The resulting type will have all the properties of the intersected types. 

## Type vs Interface [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/a7962b6e7d7e49fe97bae89a74b9b165c2bc0326/TypeScript/src/Tscript2.ts)

In TypeScript, both type and interface are used to define custom types, but they have some differences and specific use cases.

### Type

Alias for any type: You can use type to create an alias for any type, including primitives, unions, intersections, and tuples. Union and Intersection Types: The type can be used to create union and intersection types. Cannot be re-opened: Once a type is defined, it cannot be augmented with additional properties.

### Interface

Object shape: Primarily used to define the shape of an object. Extends and Implements: Interfaces can extend other interfaces and can be implemented by classes. Merging: Interfaces can be merged, allowing you to add properties to an existing interface.

### Key Differences

1. Flexibility: The type is more flexible since it can represent a wider variety of types, including primitives, unions, and intersections.

2. Extensibility: interface is more suited for defining the structure of objects and is extendable via interface merging and inheritance.

3. Re-opening: The interface can be merged and extended, which is not possible with type.

### When To Use Which

1. Use interface when you want to define the shape of an object or when you need to use extends or implements for extending interfaces or classes.

2. Use type when you need to define complex types like unions, and intersections, or when you need to alias primitive types.


