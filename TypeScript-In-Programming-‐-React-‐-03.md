# useReducer In React TypeScript

```tsx
type StateType = {
  count: number
}

type ActionType = { type: "Increment", payload: number } | { type: "Decrement", payload: number }
```

```tsx
const initialState: StateType = {
  count: 0
}
```

```tsx
const Reducer = (state: StateType, action: ActionType):StateType => {
  switch (action.type) {
    case "Increment":
      return { count: state.count + action.payload }
    case "Decrement":
      return { count: state.count - action.payload }
    default:
      return state;
  }
}
```

```tsx
import { useReducer } from "react";
export const App = () => {
  const [state, dispatch] = useReducer(Reducer, initialState);

  const Increment = ():void => {
    dispatch({
      type: "Increment",
      payload: 1
    })
  }

  const Decrement = ():void => {
    dispatch({
      type: "Decrement",
      payload: 1
    })
  }
  return (
    <>
      <h1>useReducer Count Increment & Decrement</h1>
      <button onClick={Increment}>+</button>
      <p>{state.count}</p>
      <button onClick={Decrement}>-</button>
    </>
  );
}
```