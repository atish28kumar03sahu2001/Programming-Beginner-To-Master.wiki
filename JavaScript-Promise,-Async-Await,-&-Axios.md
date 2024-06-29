## Promises In JavaScript

A javascript Promise object contains both the producing code and calls to the consuming code. When the producing code obtains the result, it should call one of the two callbacks. For Success myresolve(result value), For Error myreject(error object). A javascript promise object can be “pending”, “fulfilled”, or “rejected”. 

The Promise object supports two properties: state and result. While a Promise object is "pending" (working), the result is undefined. When a Promise object is "fulfilled", the result is a value. When a Promise object is "rejected", the result is an error object.

## .then() & .catch() In JavaScript

The then() and catch() methods are used to handle promises in JavaScript. Promises are a way of representing an asynchronous operation, such as a network request or a database lookup. When a promise is created, it is in a "pending" state. It will eventually resolve to a value or reject with an error.

The then() method takes a function as an argument. This function will be called when the promise resolves. The function will receive the resolved value as an argument. The catch() method takes a function as an argument. This function will be called when the promise is rejected. The function will receive the rejection reason as an argument.

## Advantages & Disadvantages

### Advantages

1. Promises improve the readability of asynchronous code, making it easier to follow the flow of operations.

2. Promises have a built-in error-handling mechanism using .catch(), which makes it easier to handle errors in one place.

3. Promises help avoid the so-called "callback hell" (nested callbacks), leading to more maintainable and scalable code.

4. Promises can be chained together, allowing sequential execution of asynchronous tasks and passing results from one task to the next.

5. Promises can be composed using methods like Promise.all, Promise.race, Promise.allSettled, and Promise.any, enabling powerful concurrent operations.

### Disadvantages

1. Promises can be confusing for beginners due to the introduction of new concepts and methods. Debugging promise chains can be tricky, especially when dealing with long chains or nested promises.

2. Promises introduce some performance overhead compared to simple callbacks due to additional abstraction layers.

3. While .catch() helps in handling errors, it can become complex to manage errors in deeply nested or multiple-chained promises. Improper use of promises can still lead to callback-like structures, especially with nested promise chains.

```javascript
let promise1 = num => {
    return new Promise((resolve, reject) => {
        if(num <= 20) {
            resolve("Smaller Than 20");
        } else {
            reject("Greater Than 20");
        }
    })
}
promise1(25)
    .then(msg => {
        console.log(msg);
    })
    .catch(error => {
        console.log(error);
    })
```

## Promise.all() In JavaScript

Promise.all is a method in JavaScript that takes an iterable (such as an array) of promises as input and returns a single promise. This returned promise resolves when all the input promises have been resolved or rejected if any of the input promises are rejected.

1. Aggregate Promises: Promise.all allows you to aggregate multiple promises into a single promise.

2. Wait for All: The resulting promise from Promise.all will only resolve when all the promises in the iterable have resolved.

3. Error Handling: If any of the promises in the iterable rejects, Promise.all immediately rejects with the reason of the first promise that rejects.

```javascript
let promise1 = new Promise(resolve => {
    setTimeout(()=>resolve("Promise 1"),2000);
})
let promise2 = new Promise(resolve => {
    setTimeout(()=>resolve("Promise 2"),2000);
})
let promise3 = new Promise(resolve => {
    setTimeout(()=>resolve("Promise 3"),2000);
})
Promise.all([promise1, promise2, promise3])
    .then(msg => {
        console.log(msg);
    })
    .catch(error => console.log(error));
```

## Promise.race() In JavaScript

Promise.race is a method in JavaScript that takes an iterable (such as an array) of promises and returns a single promise that resolves or rejects as soon as the first promise in the iterable resolves or rejects.

1. First Settled Promise: The promise returned by Promise.race settles as soon as the first promise in the iterable settles, whether it resolves or rejects. 

2. Useful for Timeouts: Promise.race is useful for implementing timeout functionality or for scenarios where you need the result of the fastest promise.

3. Purpose: Returns a promise that settles as soon as the first promise in the iterable settles. 

4. Resolution: Resolves with the value of the first resolved promise. 

5. Rejection: Rejects with the reason for the first rejected promise. 

6. Use Cases: Useful for implementing timeouts or when you need the result of the fastest promise.

```javascript
const promise1 = new Promise(reject => {
    setTimeout(()=>{
        reject("ONE")
    }, 100);
})
const promise2 = new Promise(resolve => {
    setTimeout(()=>{
        resolve("TWO")
    }, 200);
})
Promise.race([promise1, promise2])
    .then(value => {
        console.log(value);
    })
    .catch(error => {
        console.log(error);
    })
```

## Promise.allSettled

Promise.allSettled is a method in JavaScript that takes an iterable of promises and returns a promise that resolves after all of the given promises have either been resolved or rejected. Unlike Promise.all, which short-circuits when any promise is rejected, Promise.allSettled waits for all promises to settle (either resolve or reject) and provides an array of objects describing the outcome of each promise.

1. Waits for All Promises: Promise.allSettled waits for all promises to settle, regardless of whether they are resolved or rejected. 

2. Provides Results: The resulting promise resolves with an array of objects that describe the outcome (status and value/reason) of each promise. Useful for Aggregated 

3. Results: Particularly useful when you want to know the result of all promises, even if some fail.

4. Purpose: Aggregates multiple promises into a single promise that resolves after all input promises settle. 

5. Resolution: Resolves with an array of objects describing the outcome (status and value/reason) of each promise. 

6. No Short-Circuit: Unlike Promise.all, it does not short-circuit if a promise is rejected. 

7. Use Cases: Useful for scenarios where you need to know the outcome of all promises, regardless of whether they succeed or fail.

```javascript
let promise1 = new Promise(resolve => {
    setTimeout(() => {
        resolve("Promise1");
    }, 1000);
});

let promise2 = new Promise((resolve, reject) => {
    setTimeout(() => {
        reject("Promise2");
    }, 2000);
});

let promise3 = new Promise(resolve => {
    setTimeout(() => {
        resolve("Promise3");
    }, 3000);
});

Promise.allSettled([promise1, promise2, promise3])
    .then((results) => {
        results.forEach((result) => {
            if (result.status === "fulfilled") {
                console.log(`Fulfilled: ${result.value}`);
            } else {
                console.log(`Rejected: ${result.reason}`);
            }
        });
    });
```
## Promise.any In JavaScript

Promise.any is a method that takes an iterable of promises and returns a single promise that resolves as soon as any of the input promises resolve. If none of the input promises resolve (i.e., they all reject), then the returned promise rejects with an AggregateError that aggregates all the rejection reasons. 

1. First Fulfilled Promise: Promise.any resolves with the value of the first fulfilled promise in the iterable. 

2. Aggregate Rejection: If all input promises are rejected, it rejects with an AggregateError containing all rejection reasons. 

3. Non-Short-Circuiting for Rejections: Unlike Promise.race, which can resolve or reject with the first settled promise, Promise.any only resolves with the first fulfilled promise.

4. Purpose: Returns a promise that resolves with the value of the first fulfilled promise in the iterable. 

5. Resolution: Resolves with the value of the first fulfilled promise. 

6. Rejection: Rejects with an AggregateError if all input promises are rejected. 

7. Use Cases: Useful for scenarios where you want the fastest successful result and can ignore failures.

```javascript
let promise1 = new Promise((resolve, reject) => {
    setTimeout(() => {
        reject("Promise1");
    }, 1000);
});

let promise2 = new Promise(resolve => {
    setTimeout(() => {
        resolve("Promise2");
    }, 2000);
});

let promise3 = new Promise(resolve => {
    setTimeout(() => {
        resolve("Promise3");
    }, 3000);
});

Promise.any([promise1, promise2, promise3])
    .then((value) => {
        console.log(value);
    })
    .catch(error => console.log(error));
```

## Async/Await In JavaScript

Async/await is a modern way to handle asynchronous operations in JavaScript, making the code look more synchronous and readable. It's built on top of Promises, simplifying the syntax for working with them. 

Async Functions Declared using the async keyword before a function definition. This function returns a Promise. 

Await Keyword Used inside an async function to pause execution until a Promise is resolved or rejected. It can only be used inside async functions.


```javascript
async function fetchData() {
    return "Data fetched";
}
fetchData().then(data => console.log(data));
```
```javascript
async function fetchData() {
    let response = await fetch("https://api.example.com/data");
    let data = await response.json();
    return data;
}
fetchData().then(data => console.log(data));
```
1. Async Keyword: When a function is declared with async, it automatically returns a Promise. If the function returns a value, the Promise is resolved with that value. If the function throws an error, the Promise is rejected with that error.

2. Await Keyword: The await keyword can be placed before a Promise to pause the execution of the async function until the Promise is resolved or rejected. The resolved value of the Promise is then assigned to the variable.

```javascript
async function fetchData() {
    try{
        let response = await fetch("https://api.example.com/data");
        if(!response.ok){
            throw new Error("Network Response Not Ok : "+response.statusText);
        }
        let data = await response.json();
        return data;
    } catch(error) {
        console.log("There has been a problem",error);
    }
}
fetchData().then(data => console.log(data));
```

### Error Handling

Errors in async functions can be handled using try...catch blocks, making it straightforward to handle exceptions:

```javascript
async function fetchData() {
    try{
        let response = await fetch("https://api.example.com/data");
        let data = await response.json();
        return data;
    } catch(error) {
        console.log("There has been a problem",error);
    }
}
fetchData().then(data => {
    if(data) {
        console.log(data);
    }
});
```

### Parallel Execution

If you need to run multiple asynchronous operations in parallel and wait for all of them to complete, you can use Promise.all with await:

```javascript
async function fetchData() {
    try{
        let [data1, data2, data3] = await Promise.all([
            fetch("https://api.example.com/data1").then(res => res.json()),
            fetch("https://api.example.com/data2").then(res => res.json()),
            fetch("https://api.example.com/data3").then(res => res.json()),
        ])
       console.log(data1, data2, data3);
    } catch(error) {
        console.log("There has been a problem",error);
    }
}
fetchData();
```

### Sequential Execution

For sequential execution of multiple asynchronous tasks, you can use await in a series:

```javascript
async function fetchData() {
    try{
       let res1 = await fetch("https://api.example.com/data1");
       let data1 = await res1.json();

       let res2 = await fetch("https://api.example.com/data2");
       let data2 = await res2.json();

       let res3 = await fetch("https://api.example.com/data3");
       let data3 = await res3.json();

       console.log(data1, data2, data3);
    } catch(error) {
        console.log("There has been a problem",error);
    }
}
fetchData();
```

## Benefits Of Async/Await

1. Readability: Code looks synchronous, making it easier to read and maintain. 

2. Error Handling: Easier with try...catch compared to handling multiple then and catch blocks in Promises. 

3. Debugging: Easier to debug due to a more straightforward, linear code flow.

Async/await simplifies writing and managing asynchronous code in JavaScript. It allows for more readable and maintainable code, especially when dealing with complex asynchronous operations.

## Difference Between Async/Await & Promise

Async/await and Promises are both used to handle asynchronous operations in JavaScript, but they offer different syntax and approaches to manage these operations.

1. Definition
* Promises are objects representing the eventual completion or failure of an asynchronous operation and its resulting value.
* async/await is syntactic sugar built on top of Promises, making asynchronous code look and behave more like synchronous code.

2. Syntax and Readability:
* Promises: Require chaining then, catch, and finally methods. Can become harder to read with multiple chained operations.
* Async/Await: Uses async functions and the await keyword to make asynchronous code look synchronous. Easier to read and write, especially for complex sequences of asynchronous operations.

3. Error Handling:
* Promises: Use .catch() for handling errors.
* Async/Await: Use try...catch blocks for handling errors, which is more in line with traditional synchronous error handling.

4. Flow Control:
* Promises: Operations can be chained, and you can handle each step of the process.
* Async/Await: Allows writing code in a top-to-bottom fashion, making it easier to understand the sequence of operations.

5. Debugging:
* Promises: Debugging can be more challenging due to the callback structure and chaining.
* Async/Await: Easier to debug because the code structure is more linear and similar to synchronous code.

6. Sequential vs. Parallel Execution:
* Promises: Can run multiple asynchronous operations in parallel using Promise.all and handle the results when all of them are resolved.
* Async/Await: Typically runs asynchronous operations sequentially, but can also handle parallel execution with Promise.all.

## Promise Advantages

1. Chaining: Promises allow chaining with .then(), which helps in handling multiple asynchronous operations in sequence. 

2. Error Handling: Using .catch(), promises provide a clear way to handle errors at any point in the chain. 

3. Readability: Promises are a significant improvement over callback hell, making the code more readable and manageable.

```javascript
let func = new Promise((resolve, reject) => {
    let x = 50;
    if(x >= 100){
        resolve(`resolve : ${x}`);
    } else {
        reject(`reject : ${x}`);
    }
})
func.then(msg => console.log(msg))
 .catch(error => console.log(error))
```

## Async/Await Advantages

1. Synchronous-Like Code: async/await makes asynchronous code look and behave more like synchronous code, which improves readability and maintainability. 

2. Error Handling: Using try...catch blocks with async/await allows for more straightforward and familiar error handling. 

3. Debugging: Debugging is generally easier with async/await because the stack traces are more straightforward and resemble those of synchronous code.

```javascript
let func = new Promise((resolve, reject) => {
    let x = 50;
    if(x >= 100){
        resolve(`resolve : ${x}`);
    } else {
        reject(`reject : ${x}`);
    }
})
async function handle() {
    try {
        let res = await func;
        console.log(res);
    } catch(error) {
        console.log(error);
    }
}
handle();
```

## Axios In JavaScript

Axios is a popular JavaScript library used for making HTTP requests from a browser or Node.js. It simplifies the process of interacting with APIs, providing an easy-to-use and powerful interface for sending and receiving data.

### Key Features Of Axios

1. Promise-based: Axios uses Promises, which makes it easy to handle asynchronous operations. This allows for cleaner and more manageable code using .then() and .catch() methods.

2. Request Interception: Axios allows you to intercept requests before they are sent and responses before they are handled, providing a way to modify or log requests/responses.

3. Response Transformation: You can transform the response data before it is passed to your then/catch method.

4. Automatic Transformations: It automatically transforms JSON data.

5. Cancellation: Axios supports request cancellation using the CancelToken API.

6. Timeouts: You can set timeouts on requests, which can help handle scenarios where a request might hang indefinitely.

7. Support for Older Browsers: Axios has wide support across different browsers, including older versions of Internet Explorer.

8. Client-Side Support for Protecting Against XSRF: It includes a built-in method to handle Cross-Site Request Forgery (XSRF) attacks.

### Install Axios using npm or include directly in HTML 

`npm install axios`

```html
<script src="https://cdn.jsdelivr.net/npm/axios/dist/axios.min.js"></script>
```

### Making A GET Request

```javascript
axios.get('https://api.example.com/data')
  .then(response => {
    console.log(response.data);
  })
  .catch(error => {
    console.error('Error fetching data:', error);
  });
```

### Making A POST Request

```javascript
axios.post('https://api.example.com/data', {
  name: 'John Doe',
  age: 30
})
  .then(response => {
    console.log(response.data);
  })
  .catch(error => {
    console.error('Error posting data:', error);
  });
```

### Update Example (PUT)

```javascript
// Update resource using PUT method
axios.put('https://api.example.com/resource/1', {
  name: 'Jane Doe',
  age: 25
})
  .then(response => {
    console.log('Resource updated:', response.data);
  })
  .catch(error => {
    console.error('Error updating resource:', error);
  });
```

### Update Example (PATCH)

```javascript
// Update resource using PATCH method
axios.patch('https://api.example.com/resource/1', {
  age: 26
})
  .then(response => {
    console.log('Resource updated:', response.data);
  })
  .catch(error => {
    console.error('Error updating resource:', error);
  });
```

### Delete Example

```javascript
// Delete resource using DELETE method
axios.delete('https://api.example.com/resource/1')
  .then(response => {
    console.log('Resource deleted:', response.data);
  })
  .catch(error => {
    console.error('Error deleting resource:', error);
  });
```