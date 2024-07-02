## Custom Hook

In React, a custom hook is a JavaScript function that allows you to extract and reuse logic across multiple components. Custom hooks leverage React's built-in hooks (like useState, useEffect, etc.) to create reusable stateful logic that can be shared between components, making the code cleaner and more maintainable.

### Key Points About Custom Hooks

1. Naming Convention: Custom hooks follow the naming convention of starting with the word use—for example, useFetch, useAuth, etc.

2. Functionality: They can encapsulate complex logic, side effects, or any stateful behavior that needs to be reused.

3. Reusability: Using custom hooks can avoid duplicating code and promote reusability.

4. Separation of Concerns: Custom hooks help separate logic from UI, making components more focused and easier to manage.

5. Composition: Custom hooks can call other hooks, including other custom hooks, allowing for modular and composable code.

## Counter Increment & Decrement

```jsx
import { useState } from "react";
const Counter = (value) => {
    const [count, setCount] = useState(value);

    const increment = () => {
        setCount(prev => prev + 1);
    }
    const decrement = () => {
        setCount(prev => prev - 1);
    }
    return {count, increment, decrement};
}
export default Counter;
```
```jsx
import React from "react";
import Counter from "./Custom_Hook/Counter";
export const App = () => {
  const {count, increment, decrement} = Counter(0);
  return (
    <>
        <button onClick={increment}>+</button>
        <h1>{count}</h1>
        <button onClick={decrement}>-</button>
    </>
  );
}
```
## UseFetech Custom Hook

```jsx
import { useEffect, useState } from "react"

export const UseFetch = (url) => {
    const [data, setData] = useState([]);

    useEffect(() => {
        const fetchData = async () => {
            try {
                const res = await fetch(url);
                const result = await res.json();
                const filt = result.map(({ title, price }) => ({ title, price }));
                setData(filt);
            } catch (error) {
                alert(error);
            }
        }
        fetchData();
    }, [url]);
    return { data };
}
```

```jsx
import React from "react";
import {UseFetch} from "./Custom_Hook/UseFetch";
export const App = () => {
  const { data } = UseFetch("https://fakestoreapi.com/products")
  return (
    <>
      <div>
        {data.map((product, index) => (
          <div key={index}>
            <p>{product.title}</p>
            <p>{product.price}</p>
          </div>
        ))}
      </div>
    </>
  );
}
```