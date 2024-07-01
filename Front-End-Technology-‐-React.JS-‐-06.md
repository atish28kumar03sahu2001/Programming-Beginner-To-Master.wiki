React Hooks and why were they introduced?
useState, useEffect, useRef, controlled & Uncontrolled component, useCallback, useMemo, useReducer, Context API, Router, Redux, Redux Tool Kit

## React Hooks Why & Where They Introduced?

React Hooks are functions that let you use state and other React features in functional components. They were introduced in React 16.8 to address several issues with class components, making it easier to reuse logic across components, manage component states, and improve code readability.

Before Hooks, functional components were stateless and couldn't hold their state or lifecycle methods. To add state or lifecycle methods, developers had to convert them into class components, which could lead to complex and hard-to-maintain code, especially for components that needed both UI logic and lifecycle methods.

Hooks allow developers to use state and other React features in functional components without the need for classes. They provide a more direct way to use React concepts like state, context, refs, and lifecycle methods, simplifying component logic and making it easier to understand and maintain.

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

