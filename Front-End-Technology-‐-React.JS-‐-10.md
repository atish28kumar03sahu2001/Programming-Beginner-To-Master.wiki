# useReducer Hook In React 

The useReducer Hook in React is used to manage complex state logic more centrally and predictably. It is similar to the useState Hook, but instead of directly modifying the state, it uses a reducer function to update it based on the action dispatched to it.

# Compare & Contrast The useState & useReducer Hooks

## Purpose

1. useState: useState manages a simple state where the next state depends only on the previous state. It is suitable for managing independent pieces of state or state that do not require complex transitions.

2. useReducer: useReducer is used for managing complex state logic where the next state depends on both the previous state and an action. It is suitable for managing a state that involves multiple actions and complex state transitions.

## State Updates

1. useState: With useState, state updates are done by directly calling the state setter function and passing the new state value.

2. useReducer: With useReducer, state updates are done by dispatching actions to a reducer function, which then returns the new state based on the current state and the action.

## Redability & Maintainability

1. useState: useState is simpler and easier to use for managing a simple state. It can lead to more concise and readable code for simple state management.

2. useReducer: useReducer can be more complex and require more boilerplate code, especially for managing complex state logic. However, it can lead to more maintainable code for complex state management as it centralizes the state logic in a single reducer function.

## Performance

1. useState: For simple state management, useState may be more performant as it does not involve the additional overhead of a reducer function.

2. useReducer: For complex state management, useReducer may be more performant as it can lead to more efficient updates, especially when the state logic involves multiple actions and transitions.

# useReducer Example 01

## Create A Reducer Function
```jsx
export const initialState = {
    count: 0
}

export const Reducer = (state, action) => {
    switch(action.type) {
        case "Increment":
            return {
                count: state.count += 1
            }
        
        case "Decrement":
            return {
                count: state.count -= 1
            }

        default:
            throw new Error();
    }
}
```
## Use The Reducer Function Using useReducer
```jsx
import { useReducer } from "react";
import { Reducer, initialState } from "./Reducer";

export const Exp1 = () => {
    const [state, dispatch] = useReducer(Reducer, initialState);
    return(
        <>
            <div style={{border:"2px solid black",margin:"10px",padding:"10px",display:"flex"}}>
                <button style={{margin:"10px"}} onClick={()=> dispatch({type:"Increment"})}>+</button>
                <p>{state.count}</p>
                <button style={{margin:"10px"}} onClick={()=> dispatch({type:"Decrement"})}>-</button>
            </div>
        </>
    );
}
```