## React Hooks Why & Where They Introduced?

React Hooks are functions that let you use state and other React features in functional components. They were introduced in React 16.8 to address several issues with class components, making it easier to reuse logic across components, manage component states, and improve code readability.

Before Hooks, functional components were stateless and couldn't hold their state or lifecycle methods. To add state or lifecycle methods, developers had to convert them into class components, which could lead to complex and hard-to-maintain code, especially for components that needed both UI logic and lifecycle methods.

Hooks allow developers to use state and other React features in functional components without needing classes. They provide a more direct way to use React concepts like state, context, refs, and lifecycle methods, simplifying component logic and making it easier to understand and maintain.

React Hooks are functions that allow developers to use state and other React features in functional components. They enable state and lifecycle features in functional components, reducing the need for class components.

In React, a "hook" refers to a special function that allows you to use state and other React features in functional components. React hooks were introduced in React version 16.8 to enable functional components to manage state and side effects, traditionally the domain of class components.

A Hook is a special function that lets you "hook into" React Feature. For example: useState is a Hook that lets you add react State to Function Components. If you write a function component and realize you need to add some state to it, previously you had to convert it to a class. now you can use a hook inside the existing function component.

Hooks are the new feature introduced in the React 16.8 version. It allows you to use state and other react features without writing a class. Hooks are the functions that “hook into” react state and lifecycle features from function components. It doesn’t work inside classes. Hooks should always be used at the top level of the react functions. Node version 6 or above. NPM version 5.2 or above is the minimum requirement.

## Rules Using In Hook

1. Always Write It Inside The Component Or Function.
2. Component name must be PascalCase (First Letter Should Be Uppercase)
3. We Can Directly Import Or We Can Directly Write It Using React.hookName
4. Don't call Hooks inside loops, conditions, or nested functions.

## What are state variables in react? How are they different from normal variables? How do we decide when to use states and when to use normal variables?

State variables in React are used to manage the internal state of a component. They are different from normal variables in that they are used to store and update data that affects the component's rendering. State variables are declared using the useState() hook and should be used when the data needs to be changed dynamically and affect the component's UI.

**When To Use State Variable**

1. When the data needs to be changed dynamically based on user interactions or other factors.

2. When the data is local to a component and does not need to be shared with other components.

**When to use normal variables**

1. When the data does not change and does not affect the component's rendering.

2. When the data is passed down from parent components as props.

## useState Hook In React

useState() is a React hook that allows functional components to manage state. It returns an array with two elements: the current state value and a function that lets you update it. useState() takes the initial state as an argument and returns the current state value and a function to update the state.

The useState hook in React is a function that allows functional components to manage local state. It takes an initial state value as an argument and returns an array containing the current state value and a function to update that value.

The useState Hook is used in functional components to add a state to the component. It returns an array with two elements: the current state value and a function that lets you update it. Here's an example of how useState works:

### useState Example 

```jsx
import React,{useState} from 'react';
export function App(props) {
  const [num, setNum] = useState(0);
  return (
    <div className='App'>
      <button onClick={()=>setNum(num + 1)}>+</button>
      <p>{num}</p>
      <button onClick={() =>setNum(num - 1)}>-</button>
    </div>
  );
}
```
```jsx
import React,{useState} from 'react';

const [num, setNum] = useState(0);
```
Line number 1 imports React and the useState hook from the React library. The useState hook is used to add state management to functional components.

Line Number 2 Here, the useState hook is called with an initial state value of 0. It returns an array with two elements. `num` is The current state value, initialized to 0. `setNum` is A function that can be used to update the state value. 

## useEffect Hook In React

The useEffect Hook can return a cleanup function that will be called when the component unmounts or before the effect runs again due to a dependency change. This allows for managing subscriptions or cleaning up resources.

useEffect is a hook provided by React, you tell React that your component needs to do something after render. React will remember the function you passed we'll refer to it as our effect, and call it later after performing the DOM update. 

By default, it runs both after the first render and after every update. The useEffect hook in React is a special addition to the component lifecycle. instead of thinking in terms of "mounting" and "updating" you might find it easier to think that effects happen after rendering. React guarantees the DOM has been updated by the time it runs the effects.

if you are familiar with the react class lifecycle method you can think of the useEffect hook as `componentDidMount`, `componentDidUpdate`, and `componentWillUnmount` combined.

### useEffect Example - 01
```jsx
import React, { useEffect, useState } from 'react';
export const App = () => {
  const [name, SetName] = useState();
  const func1 = () => {
    SetName("Maks Void!");
  }
  useEffect(()=>{
   if(name === "Maks Void!") {
    alert("Name Updated");
   } else {
    alert("Name Not Updated");
   }
},[name])
  return <>
      <button onClick={func1}>Click Me</button>
      <p>{name}</p>
    </>
}
```
### useEffect Example - 02
```jsx
import React, { useEffect, useState } from 'react';
export const App = () => {
  const [posts, setPosts] = useState([]);
  useEffect(() => {
    const func1 = async () => {
      try {
        const res = await fetch("https://jsonplaceholder.typicode.com/posts");
        const data = await res.json();
        setPosts(data);
      } catch (error) {
        console.error("Error Fetching The Post : ", error);
      }
    }
    func1();
  }, [])
  return <>
    <h1>Posts</h1>
    <ul>
      {posts.map(post => (
        <li key={post.id}>
          <p>{post.title}</p>
        </li>
      ))}
    </ul>
  </>
}
```
## useRef Hook In React

The useRef hook in React is used to create a mutable ref object whose .current property can hold a mutable value that persists across renders. It allows you to access DOM nodes or React elements directly within functional components, among other use cases.

```jsx
import React, { useRef, useState } from 'react';
export const App = () => {
  const name = useRef();
  const email = useRef();
  const [obj, SetObj] = useState({});
  const func1 = (e) => {
    e.preventDefault();
    let obj1 = {
      name: name.current.value,
      email: email. current.value,
    }
    SetObj(obj1);
  }
  return <>
    <form onSubmit={func1}>
      <input type = "text" placeholder='name' ref={name} />
      <input type='text' placeholder='email' ref={email} />
      <input type='submit' />
    </form>
    <p>{obj.name}</p>
    <p>{obj.email}</p>
  </>
}
```
## Difference Between Controlled & Uncontrolled Component

### Controlled Components

In a controlled component, the form data is managed by the state of the React component. The value of the form elements is controlled by the state, and any changes to the form data are handled by React’s state updates.

1. The component's state is the "single source of truth" for the form data.

2. Form data is handled through React state and event handlers.

3. The form elements receive their values from the state and notify the state of changes.

```jsx
import React, { useState } from 'react';

const ControlledFormExample = () => {
  const [value, setValue] = useState('');

  return (
    <input
      type="text"
      value={value}
      onChange={(e) => setValue(e.target.value)}
    />
  );
};
```

### Uncontrolled Components

In an uncontrolled component, the form data is managed by the DOM itself rather than by the React state. The component does not directly control the form data but instead accesses the DOM elements when needed.

1. The form data is managed by the DOM.

2. Form data is accessed via refs to interact with the DOM directly.

3. Changes are not immediately reflected in the state.

```jsx
import React, { useRef } from 'react';

const UncontrolledFormExample = () => {
  const inputRef = useRef();

  return (
    <input
      type="text"
      ref={inputRef}
    />
  );
};
```
## useCallback Hook In React JS

The useCallback hook in React is a powerful tool for optimizing performance in functional components. Here's a detailed explanation of what it does and how to use it effectively. useCallback is a React hook that returns a memoized version of a callback function. This means that the function is only recreated when its dependencies change, which can help prevent unnecessary re-renders and improve performance. 

When you pass a callback function as a prop to a child component, a new instance of the function is created every time the parent component re-renders. This can cause the child component to re-render unnecessarily, even if the actual logic of the callback hasn’t changed. By using useCallback, you can ensure that the callback function reference stays the same between renders unless its dependencies change.

### useCallback Example

```jsx
import React, { useCallback, useState } from 'react';
export const App = () => {
  const dataItem  = ["Maks", "Void", "Lipun", "John", "Montu", "Rayan", "Somu"];
  const [show, SetShow] = useState([]);
  const func = useCallback(() => {
    SetShow(dataItem);
  },[dataItem]);
  return <>
    <button onClick={func}>Click Here</button>
    <div>
      {show.map((item, index)=>(
        <p key={index}>{item}</p>
      ))}
    </div>
    <p>Total Item: {show.length}</p>
  </>
}
```
## useMemo Hook In React JS

The useMemo hook in React is a performance optimization tool that allows you to memoize the result of a computation. This means that React will remember the result of a function and only recompute it when one of its dependencies changes. This can help prevent expensive calculations from being performed on every render. 

If you have a computationally expensive calculation, you can use useMemo to memoize the result so that the calculation is only performed when necessary. If you want to ensure that an object or function reference stays the same between renders unless certain dependencies change, you can useMemo to achieve this. This can be useful for avoiding unnecessary re-renders of child components that depend on these objects.

### useMemo Hook Example 01

```jsx
import React, { useState, useMemo } from 'react';
const items = ["Maks", "Void", "Lipun", "Sks", "John", "Doe", "Montu"]
export const App = () => {
  const [query, setQuery] = useState('');
  const [sortOrder, setSortOrder] = useState('asc');

  const filteredAndSortedItems = useMemo(() => {
    console.log('Computing filtered and sorted items');
    return items
      .filter(item => item.includes(query))
      .sort((a, b) => {
        if (sortOrder === 'asc') return a.localeCompare(b);
        return b.localeCompare(a);
      });
  }, [items, query, sortOrder]);

  return (
    <div>
      <input type="text" value={query} onChange={(e) => setQuery(e.target.value)} placeholder="Search items" />
      <select value={sortOrder} onChange={(e) => setSortOrder(e.target.value)}>
        <option value="asc">Ascending</option>
        <option value="desc">Descending</option>
      </select>
      <ul>
        {filteredAndSortedItems.map((item, index) => (
          <li key={index}>{item}</li>
        ))}
      </ul>
    </div>
  );
};
```

### useMemo Hook Example 02

```jsx
import React, { useState, useMemo } from 'react';

const App = () => {
  const [number, setNumber] = useState(0);

  const squaredNumber = useMemo(() => {
    console.log('Calculating squared number');
    return number * number;
  }, [number]);

  return (
    <div>
      <input
        type="number"
        value={number}
        onChange={(e) => setNumber(e.target.value)}
      />
      <p>Squared Number: {squaredNumber}</p>
    </div>
  );
};

export default App;
```

## More On useMemo Hook

The useMemo Hook in React is used to memoize values. It memoizes the result of a function so that the function is only called when one of the dependencies has changed. This can be useful for optimizing performance in React by preventing expensive computations from being re-executed unnecessarily.

The useMemo Hook in React optimizes performance by memoizing the result of a function and only re-computing the result if one of the dependencies has changed. This can prevent expensive computations from being re-executed unnecessarily, improving the overall performance of your application.

1. Memorization

useMemo memoizes the result of a function. This means that if the inputs (dependencies) to the function are the same, useMemo will return the cached result instead of re-executing the function.

2. Dependency Tracking

useMemo tracks the dependencies of the memoized value. If any of the dependencies change, useMemo will recompute the value the next time the component renders.

3. Avoiding Unnecessary Calculations

By memoizing the result of a function, useMemo can prevent unnecessary calculations. For example, if a function is called in a component but the result does not change between renders, useMemo ensures that the function is only called once and the cached result is used instead.

4. Optimizing Performance

By reducing the number of unnecessary computations, useMemo can optimize the performance of your application, especially in scenarios where expensive calculations are involved or when the result of a calculation depends on state or props.

### useMemo Hook Example 03

```jsx
import React, {useState, useMemo} from 'react';
function Example() {
    const [count, setCount] = useState(0);
    const expensive = () => {
        console.log("Calculating...");
        let result = 0;
        for(let i = 0; i < 100000000; i++) {
            result += i;
        }
        return result;
    }
    const memorization = useMemo(() => expensive(),[count]);

    return (
        <div>
            <p>Count: {count}</p>
            <p>Expense Value: {memorization}</p>
            <button onClick={()=>setCount(count + 1)}>Increment</button>
        </div>
    );
}
export default Example;
```