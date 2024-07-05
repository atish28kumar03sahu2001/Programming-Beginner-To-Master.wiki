# Copy Concept In Java Programming

In Java, the concept of copying refers to creating a duplicate instance of an object. There are primarily two types of copies: shallow copy and deep copy. A shallow copy involves duplicating the top-level structure of an object, meaning that the new object will have the same primitive values and references to the same objects as the original. Consequently, changes made to the referenced objects will reflect in both the original and the copied object. Conversely, a deep copy creates a completely independent duplicate by recursively copying all objects referenced by the fields of the original object. This ensures that modifications to the copied object's fields or referenced objects do not affect the original object. Understanding these concepts is crucial for managing object mutability and ensuring data integrity in Java applications. In Java, there are primarily two types of copying mechanisms: shallow copy and deep copy. 

## Shallow Copy

A shallow copy of an object is a new instance of the same class, where the non-primitive fields (i.e., object references) of the new instance point to the same objects as those in the original instance. In other words, only the top-level structure of the object is copied, but not the objects referenced by it. The fields of the original object are copied to the new object as-is. Any changes to the mutable fields of the copied object will affect the original object, as they both refer to the same instance.

```java
class ShallowCopyExample implements Cloneable {
    int number;
    StringBuilder text;

    public ShallowCopyExample(int number, StringBuilder text) {
        this.number = number;
        this.text = text;
    }

    @Override
    protected Object clone() throws CloneNotSupportedException {
        return super.clone(); // Performs shallow copy
    }

    public static void main(String[] args) throws CloneNotSupportedException {
        StringBuilder sb = new StringBuilder("Hello");
        ShallowCopyExample original = new ShallowCopyExample(42, sb);
        ShallowCopyExample shallowCopy = (ShallowCopyExample) original.clone();

        // Displaying values before modification
        System.out.println("Original text: " + original.text);
        System.out.println("Shallow copy text: " + shallowCopy.text);

        // Modifying the text
        shallowCopy.text.append(" World");

        // Displaying values after modification
        System.out.println("Original text after modification: " + original.text); // Notice the change
        System.out.println("Shallow copy text after modification: " + shallowCopy.text);
    }
}
```

## Deep Copy

A deep copy involves creating a new instance of the object along with recursively copying all objects referenced by the fields of the original object. Thus, the new object is completely independent of the original object. Both primitive and non-primitive fields are copied. Changes to the fields of the copied object do not affect the original object and vice versa.

```java
class DeepCopyExample implements Cloneable {
    int number;
    StringBuilder text;

    public DeepCopyExample(int number, StringBuilder text) {
        this.number = number;
        this.text = text;
    }

    @Override
    protected Object clone() throws CloneNotSupportedException {
        // Creating a deep copy
        DeepCopyExample copied = (DeepCopyExample) super.clone();
        copied.text = new StringBuilder(this.text.toString());
        return copied;
    }

    public static void main(String[] args) throws CloneNotSupportedException {
        StringBuilder sb = new StringBuilder("Hello");
        DeepCopyExample original = new DeepCopyExample(42, sb);
        DeepCopyExample deepCopy = (DeepCopyExample) original.clone();

        // Displaying values before modification
        System.out.println("Original text: " + original.text);
        System.out.println("Deep copy text: " + deepCopy.text);

        // Modifying the text
        deepCopy.text.append(" World");

        // Displaying values after modification
        System.out.println("Original text after modification: " + original.text); // No change
        System.out.println("Deep copy text after modification: " + deepCopy.text);
    }
}
```

# Copy Concept In JavaScript Programming

In JavaScript, the concept of copying involves creating a duplicate of a value or an object. There are two primary types of copies: shallow copy and deep copy. A shallow copy duplicates the object's structure but does not create copies of the objects referenced by its properties; instead, it copies the references, so the original and copied objects share the same nested objects. Consequently, changes to nested objects affect both the original and the copied object. On the other hand, a deep copy creates a fully independent clone by recursively copying all nested objects and properties, ensuring that modifications to the copied object do not impact the original. Understanding these concepts is essential for managing data immutability and ensuring proper data handling in JavaScript applications. In JavaScript, there are two main types of copying mechanisms: shallow copy and deep copy. 

## Shallow Copy

A shallow copy duplicates the top-level structure of an object, but any nested objects are shared between the original and the copied object. This means changes to nested objects will affect both the original and the copied object.

```javascript
let original = { a: 1, b: { c: 2 } };
let shallowCopy = Object.assign({}, original);

console.log(shallowCopy); // { a: 1, b: { c: 2 } }

// Modifying the nested object
shallowCopy.b.c = 3;
console.log(original.b.c); // 3 (original is affected)
```

```javascript
let original = { a: 1, b: { c: 2 } };
let shallowCopy = { ...original };

console.log(shallowCopy); // { a: 1, b: { c: 2 } }

// Modifying the nested object
shallowCopy.b.c = 3;
console.log(original.b.c); // 3 (original is affected)
```
## Deep Copy

A deep copy duplicates an object and all objects nested within it, ensuring that the original and the copied object are entirely independent. Modifications to nested objects in the copied object do not affect the original object.

```javascript
let original = { a: 1, b: { c: 2 } };
let deepCopy = JSON.parse(JSON.stringify(original));

console.log(deepCopy); // { a: 1, b: { c: 2 } }

// Modifying the nested object
deepCopy.b.c = 3;
console.log(original.b.c); // 2 (original is not affected)
```

```javascript
function deepCopy(obj) {
    if (obj === null || typeof obj !== 'object') {
        return obj;
    }
    let copy = Array.isArray(obj) ? [] : {};
    for (let key in obj) {
        if (obj.hasOwnProperty(key)) {
            copy[key] = deepCopy(obj[key]);
        }
    }
    return copy;
}

let original = { a: 1, b: { c: 2 } };
let deepCopyObj = deepCopy(original);

console.log(deepCopyObj); // { a: 1, b: { c: 2 } }

// Modifying the nested object
deepCopyObj.b.c = 3;
console.log(original.b.c); // 2 (original is not affected)
```
* Shallow Copy: Copies the top-level structure of the object. Nested objects are shared between the original and the copy. Examples include Object.assign() and the spread operator.

* Deep Copy: Recursively copies all levels of the object, creating fully independent duplicates. Examples include using JSON.parse() with JSON.stringify() and custom recursive functions.