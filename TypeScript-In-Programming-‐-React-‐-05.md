# Redux Tool Kit In React TypeScript

```tsx
import ReactDOM from 'react-dom/client'
import {App} from './App.tsx'
import './index.css'
import { Provider } from 'react-redux'
import { store } from './Components/redux.ts'

ReactDOM.createRoot(document.getElementById('root')!).render(
  <>
   <Provider store={store}>
   <App />
   </Provider>
  </>,
)
```
```tsx
import { useState } from "react";
import { useDispatch, useSelector } from "react-redux";
import { StateType, Increment, Decrement, IncrementByValue } from "./Components/redux";

export const App = () => {
  const [val, setVal] = useState<number>(0);
  const dispatch = useDispatch();
  const count = useSelector((state: StateType) => state.Counter.count);

  const incrementHandler = () => {
    dispatch(Increment());
  };

  const decrementHandler = () => {
    dispatch(Decrement());
  };

  const incrementByValueHandler = () => {
    setVal(0);
    dispatch(IncrementByValue(val));
  };

  return (
    <>
      <h1>Redux Toolkit</h1>
      <div style={{ display: "flex", border: "2px solid black", margin: "10px" }}>
        <button onClick={incrementHandler}>+</button>
        <p>{count}</p>
        <button onClick={decrementHandler}>-</button>
      </div>

      <div style={{ display: "flex", border: "2px solid blue", margin: "10px", padding: "10px" }}>
        <h2>Count Value: {count}</h2>
        <input
          type="number"
          placeholder="Enter Number"
          value={val}
          onChange={(e) => setVal(Number(e.target.value))}
        />
        <button disabled={val < 0} onClick={incrementByValueHandler}>Add</button>
      </div>
    </>
  );
};
```
```tsx
import { PayloadAction, configureStore, createSlice } from "@reduxjs/toolkit";

export interface StateType {
  Counter: {
    count: number;
  };
}

const initialState: StateType["Counter"] = { count: 0 };

const RootSlice = createSlice({
  name: "Counter",
  initialState,
  reducers: {
    Increment: (state) => {
      state.count += 1;
    },
    Decrement: (state) => {
      state.count -= 1;
    },
    IncrementByValue: (state, action: PayloadAction<number>) => {
      state.count += action.payload;
    },
  },
});

export const { Increment, Decrement, IncrementByValue } = RootSlice.actions;

export const store = configureStore({
  reducer: {
    Counter: RootSlice.reducer,
  },
});
```