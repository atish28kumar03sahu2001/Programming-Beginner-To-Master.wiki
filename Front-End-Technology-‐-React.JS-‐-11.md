# React Redux In Front-End Technology

## What Is Redux & Why Is It Used With React

Redux is a predictable state container for JavaScript applications, primarily used with React or any other view library/framework. It helps predictably manage the application's state, making developing, testing, and maintaining complex applications easier.

**Centralized State Management** Redux stores the entire application's state in a single store, making it easy to access and modify the state from any component without passing down props through multiple levels of the component tree.

**Predictable State Changes** Redux uses pure functions called reducers to specify how the application's state changes in response to actions. This makes it easier to understand and debug the application's state changes.

**Debugging** Redux provides developer tools that allow you to track every action that has been dispatched and see how the state changes over time. This can be extremely helpful for debugging complex applications.

**Middleware** Redux middleware can add functionality to Redux, such as logging, asynchronous API calls, or routing. This makes it easy to extend Redux's functionality to suit the needs of your application.

**Community and Ecosystem** Redux has a large community and ecosystem of libraries and tools that integrate seamlessly with Redux, making it easy to add features like time travel debugging, persistence, and more to your application.

## Explain The Role Of Actions & Reducers In Redux

### Actions

1. Actions are plain JavaScript objects that represent an intention to change the state. They contain a type field that describes the type of action being performed.

2. Actions can also include additional data (payload) that is needed to make the state change. For example, an action to add a new to-do item might include the text of the to-do item.

3. Actions are typically created using action creator functions, which are functions that return action objects. For example, an action creator for adding a todo item might look like this:

4. Actions are then dispatched to the Redux store using the dispatch function. This is typically done in React components or other parts of the application that need to trigger state changes.

### Reducer

1. Reducers are pure functions that specify how the application's state changes in response to actions. Each reducer takes the current state and an action as arguments, and returns the new state.

2. Reducers should not mutate the state directly but instead return a new state object that represents the updated state. This ensures that Redux can properly track state changes and trigger re-renders in React components.

3. Reducers are typically combined using the combineReducers utility function provided by Redux. This allows you to split your reducer logic into smaller, more manageable functions that each handle a specific part of the state.

4. By using actions and reducers, Redux provides a predictable state management pattern that makes it easier to understand and debug how the application's state changes over time.

## How Do You Connect Redux To A React Application

**Install Redux** First, you need to install Redux and React-Redux (the official Redux bindings for React) using npm or yarn.

**Create a Redux Store** Create a Redux store that holds the complete state tree of your application. You typically do this in your main application file (e.g., index.js).

**Provider Component** Wrap your application with the Provider component from React-Redux. This makes the Redux store available to any nested components that need access to it.

**Connect Components** Use the connect function from React-Redux to connect your components to the Redux store. This function takes two arguments: mapStateToProps and mapDispatchToProps.

   * **mapStateToProps** This function maps the state from the Redux store to the props of your component. It receives the current state as an argument and should return an object containing the props you want to pass to your component.

   * **mapDispatchToProps** This function maps Redux actions to your component's props. It receives the dispatch function as an argument and should return an object containing action creators that you want to use in your component.

** Accessing State in Components** Once you've connected your component to the Redux store, you can access the state and dispatch actions as props in your component. For example, the count prop in the Counter component above is mapped to the count property in the Redux store, and the increment prop is mapped to the increment action creator.

## Describe The useSelector & useDispatch Hooks In React Redux

### useSelector Hook

1. The useSelector hook allows you to extract data from the Redux store state in a functional component. It takes a selector function as an argument and returns the selected part of the Redux state.

2. The selector function receives the entire Redux state as its argument and should return the specific piece of state that the component needs.

3. Here's an example of how you might use useSelector in a component to access a count variable from the Redux store

### useDispatch Hook

1. The useDispatch hook returns a reference to the dispatch function provided by the Redux store. It allows you to dispatch actions to update the Redux state from within a functional component.

2. You can use useDispatch to dispatch actions directly in your component without having to use the connect higher-order component.

# Redux Example 01

## Create Actions 

```jsx
export const ADD_TODO = 'ADD_TODO';
export const DELETE_TODO = 'DELETE_TODO';
export const UPDATE_TODO = 'UPDATE_TODO';
export const SET_CURRENT_TODO = 'SET_CURRENT_TODO';

export const addTodo = (todo) => ({
  type: ADD_TODO,
  payload: todo,
});

export const deleteTodo = (id) => ({
  type: DELETE_TODO,
  payload: id,
});

export const updateTodo = (todo) => ({
  type: UPDATE_TODO,
  payload: todo,
});

export const setCurrentTodo = (todo) => ({
  type: SET_CURRENT_TODO,
  payload: todo,
});
```

## Create Reducers

```jsx
import { ADD_TODO, DELETE_TODO, UPDATE_TODO, SET_CURRENT_TODO } from './actions';

const initialState = {
  todos: [],
  currentTodo: null,
};

const todoReducer = (state = initialState, action) => {
  switch (action.type) {
    case ADD_TODO:
      return {
        ...state,
        todos: [...state.todos, { id: Date.now(), text: action.payload }],
      };
    case DELETE_TODO:
      return {
        ...state,
        todos: state.todos.filter((todo) => todo.id !== action.payload),
      };
    case UPDATE_TODO:
      return {
        ...state,
        todos: state.todos.map((todo) =>
          todo.id === action.payload.id ? action.payload : todo
        ),
        currentTodo: null,
      };
    case SET_CURRENT_TODO:
      return {
        ...state,
        currentTodo: action.payload,
      };
    default:
      return state;
  }
};

export default todoReducer;
```

## Create Store

```jsx
import { createStore } from 'redux';
import todoReducer from './reducers';

const store = createStore(todoReducer);

export default store;
```

## Apply The Reducers Using useSelector and useDispatch

```jsx
import React, { useState, useEffect } from 'react';
import { useSelector, useDispatch } from 'react-redux';
import { addTodo, deleteTodo, updateTodo, setCurrentTodo } from '../actions';

const TodoApp = () => {
  const [text, setText] = useState('');
  const todos = useSelector((state) => state.todos);
  const currentTodo = useSelector((state) => state.currentTodo);
  const dispatch = useDispatch();

  useEffect(() => {
    if (currentTodo) {
      setText(currentTodo.text);
    } else {
      setText('');
    }
  }, [currentTodo]);

  const handleAddOrUpdateTodo = () => {
    if (currentTodo) {
      dispatch(updateTodo({ ...currentTodo, text }));
    } else {
      dispatch(addTodo(text));
    }
    setText('');
  };

  return (
    <div>
      <h1>Todo List</h1>
      <input
        type="text"
        value={text}
        onChange={(e) => setText(e.target.value)}
      />
      <button onClick={handleAddOrUpdateTodo}>
        {currentTodo ? 'Update Todo' : 'Add Todo'}
      </button>
      <ul>
        {todos.map((todo) => (
          <li key={todo.id}>
            {todo.text}
            <button onClick={() => dispatch(deleteTodo(todo.id))}>Delete</button>
            <button onClick={() => dispatch(setCurrentTodo(todo))}>Update</button>
          </li>
        ))}
      </ul>
    </div>
  );
};

export default TodoApp;
```
## Connect The React & Redux

```jsx
import React from 'react';
import ReactDOM from 'react-dom';
import { Provider } from 'react-redux';
import store from './store';
import TodoApp from './components/TodoApp';

ReactDOM.render(
  <Provider store={store}>
    <TodoApp />
  </Provider>,
  document.getElementById('root')
);
```

## Explain The Concept Of MiddleWare In Redux

In Redux, middleware provides a way to interact with actions that are dispatched to the Redux store before they reach the reducer. It sits between the dispatch of an action and the moment it reaches the reducer, allowing you to intercept, modify, or delay actions.

Middleware in Redux follows a chain of responsibility pattern, where each middleware in the chain can process an action and pass it along to the next middleware, or stop the chain by not calling the next middleware.

### Creating Middleware

Middleware is created as a function that takes a store object as an argument. It returns another function that takes the next function as an argument. This function returns another function that takes the action being dispatched as an argument.

### Applying Middleware

Middleware is applied to the Redux store when it is created. You can use the applyMiddleware function from Redux to apply middleware to the store.

### Using Middleware

When an action is dispatched, it will first pass through the middleware before reaching the reducer. The middleware can then log the action, modify it, or perform other actions before passing it along to the next middleware or the reducer.

Middleware is commonly used in Redux for tasks such as logging actions, handling asynchronous actions (using middleware like Redux Thunk or Redux Saga) or adding additional functionality to actions.

## How Do You Handle Asynchronous Actions In Redux

Handling asynchronous actions in Redux typically involves using middleware such as Redux Thunk, Redux Saga, or Redux Observable. These middleware allow you to write action creators that return functions instead of plain action objects. These functions can then perform asynchronous operations and dispatch regular actions when the operations are complete.

### Install Redux Thunk

`npm install redux-thunk`

### Create An Async Action Creator

Instead of returning a plain action object, your action creator can return a function that takes dispatch as an argument. This function can perform asynchronous operations and dispatch regular actions based on the result.

### Dispatch The Async Action Creator

You can dispatch the async action creator in your component as usual. Redux Thunk middleware will intercept the function and call it with the dispatch function.

### Handle The Async Actions In The Reducer

Finally, you need to handle the async actions in your reducer to update the state based on the actions dispatched by the async action creator.

## Middleware Concept In React Redux

### Create The Redux Store

```jsx
import { createStore, applyMiddleware } from 'redux';
import thunk from 'redux-thunk';
import { composeWithDevTools } from 'redux-devtools-extension';
import rootReducer from './reducers';

const store = createStore(
  rootReducer,
  composeWithDevTools(applyMiddleware(thunk))
);

export default store;
```

### Create The Reducer

```jsx
const initialState = {
  loading: false,
  users: [],
  error: ''
};

const usersReducer = (state = initialState, action) => {
  switch (action.type) {
    case 'FETCH_USERS_REQUEST':
      return { ...state, loading: true };
    case 'FETCH_USERS_SUCCESS':
      return { loading: false, users: action.payload, error: '' };
    case 'FETCH_USERS_FAILURE':
      return { loading: false, users: [], error: action.payload };
    default:
      return state;
  }
};

export default usersReducer;
```

### Connect The usersReducer To rootReducer

```jsx
import { combineReducers } from 'redux';
import usersReducer from './usersReducer';

const rootReducer = combineReducers({
  users: usersReducer
});

export default rootReducer;
```

### Create Action Creators

```jsx
import axios from 'axios';

export const fetchUsers = () => {
  return async (dispatch) => {
    dispatch({ type: 'FETCH_USERS_REQUEST' });
    try {
      const response = await axios.get('https://jsonplaceholder.typicode.com/users');
      dispatch({ type: 'FETCH_USERS_SUCCESS', payload: response.data });
    } catch (error) {
      dispatch({ type: 'FETCH_USERS_FAILURE', payload: error.message });
    }
  };
};
```
### Connect Redux To React

```jsx
import React from 'react';
import ReactDOM from 'react-dom/client';
import { Provider } from 'react-redux';
import store from './store';
import App from './App';

const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(
  <Provider store={store}>
    <App />
  </Provider>
);
```
### Create The React Components

```jsx
import React, { useEffect } from 'react';
import { useSelector, useDispatch } from 'react-redux';
import { fetchUsers } from '../store/actions/usersActions';

const UsersList = () => {
  const dispatch = useDispatch();
  const usersState = useSelector((state) => state.users);

  useEffect(() => {
    dispatch(fetchUsers());
  }, [dispatch]);

  return (
    <div>
      {usersState.loading && <p>Loading...</p>}
      {usersState.error && <p>Error: {usersState.error}</p>}
      <ul>
        {usersState.users.map((user) => (
          <li key={user.id}>{user.name}</li>
        ))}
      </ul>
    </div>
  );
};

export default UsersList;
```

### Connect UsersList To App

```jsx
import React from 'react';
import UsersList from './components/UsersList';

const App = () => {
  return (
    <div className="App">
      <h1>User List</h1>
      <UsersList />
    </div>
  );
};

export default App;
```

## What Is The Purpose Of The Combine Reducers Function In Redux

The combineReducers function in Redux is used to combine multiple reducer functions into a single reducer function. It takes an object as an argument, where the keys correspond to the slice of state managed by each reducer, and the values correspond to the reducer functions themselves.

**Organizing Reducers** It helps organize your Redux application by splitting the root reducer into smaller, more manageable pieces. Each reducer function can then handle a specific slice of the state tree, making it easier to understand and maintain.

**Creating A Root Reducer** combineReducers returns a single reducer function that can be used as the root reducer in your Redux store. This root reducer will delegate actions
to the individual reducers based on the keys provided in the object passed to combineReducers.

**State Structure** It defines the structure of the state object in your Redux store. Each key in the object passed to combineReducers corresponds to a key in the state object, and the value is the state managed by the corresponding reducer.

## Redux VS useContext

Redux is a state management library for JavaScript applications, commonly used with React. It provides a centralized store to manage the state of your application and a set of rules for updating that state. useContext is a hook in React that allows you to consume context values created by the “React.createContext” API. 

While Redux is more powerful and suitable for complex state management, useContext is simpler and more lightweight, suitable for simpler use cases where a global state is not required.

## Redux VS React Context

Redux and React Context are both used for managing state in React applications, but they serve different purposes. Redux is a state management library that provides a centralized store and a set of rules for updating the state, while React Context is a feature of React that allows you to pass data through the component tree without having to pass props down manually.

Redux is typically used for complex state management, while React Context is used for simpler cases where a global state is not required.

## React Redux VS React's Context API

React Redux is an official package that provides bindings for Redux to be used with React. It provides a way to connect Redux state and actions to React components using higher-order components or hooks.

React's Context API, on the other hand, is a feature of React that allows you to create, provide, and consume context values within a component tree. While React Redux is specifically designed for use with Redux, React's Context API can be used for more general use cases where a global state is needed.

## Redux Intro

Redux is a predictable state container for JavaScript applications. It helps manage the state of your application predictably, making it easier to understand and debug your code.

## Role Of Flux In React/Redux

Flux is an architectural pattern that complements React and Redux. It helps manage data flow in your application, ensuring that changes are handled predictably. Redux is influenced by Flux, but it simplifies the concepts and provides a more straightforward approach to managing the state.

## Redux Core Principles

1. Single source of truth: The state of your whole application is stored in an object tree within a single store.

2. State is read-only: The only way to change the state is to emit an action, an object describing what happened.

3. Changes are made with pure functions: To specify how the state tree is transformed by actions, you write pure reducers.

## Advantages Of Redux

1. **Centralized state management** Redux provides a single source of truth for your application's state.

2. **Predictable state changes** Changes to the state are made explicitly through actions, making them easier to track and debug.

3. **Time-travel debugging** Redux stores the state history, allowing you to "travel back in time" to debug issues.

4. **Ecosystem** Redux has a large ecosystem of middleware and dev tools that can enhance the development experience.

### Redux Can Be Used With React Only?

No, Redux can be used with other JavaScript frameworks and libraries, such as Angular or Vue.js. However, it is most commonly used with React due to their compatibility and the strong ecosystem of Redux bindings for React.

### Component State And Redux Store?

In React, component states are used to manage local state within a component. Redux, on the other hand, is used to manage global state that needs to be shared between multiple components. While you can use component states for local state management, Redux is more suitable for managing complex or shared state.

### Redux Architecture?

Redux follows a unidirectional data flow architecture. Actions are dispatched to update the state, and reducers are used to specify how the state should change in response to actions. The updated state is then passed back to the components to re-render the UI.

### Where To Use Redux?

Redux is best suited for managing complex state that needs to be shared across multiple components or for applications with a lot of interactions and state changes. It may be overkill for simpler applications, where local component state or context API can suffice.

### Reducers In Redux?

Reducers are pure functions that specify how the application's state should change in response to actions. They take the current state and an action as arguments and return the new state. Reducers should not mutate the state directly but return a new state object.

### Redux Thunk?

Redux Thunk is a middleware for Redux that allows you to write action creators that return a function instead of an action object. This function can perform asynchronous operations, such as API calls, and dispatch actions based on the result. Thunks are commonly used for handling side effects in Redux.

