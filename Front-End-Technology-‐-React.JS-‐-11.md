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

Add from page number 32