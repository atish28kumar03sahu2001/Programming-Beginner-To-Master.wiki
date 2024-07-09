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