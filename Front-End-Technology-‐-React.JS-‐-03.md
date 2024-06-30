# <span style="color: blue;">React Life Cycle Method </span>

In React, the component lifecycle describes the phases a React component goes through from its creation to its removal from the DOM. Understanding the component lifecycle is crucial for managing state, fetching data, and performing side effects in your components. Here's an overview of the component lifecycle in React.

## 1. Mounting

### 1. constructor() 

This is before the component is mounted. You should initialize the state here and bind event handlers. The constructor() method is called before anything else when the component is initiated, and it is the natural place to set up the initial state and other initial values.

### 2. static getDerivedStateFromProps() 

This is called right before rendering when new props are received. It returns an object to update the state, or null to indicate no change is needed. The getDerivedStateFromProps() method is called before rendering the element(s) in the DOM. 

This is the natural place to set the state object based on the initial props. It takes the state as an argument and returns an object with changes to the state.

### 3. render() 

This is the only required method in a class component. It examines this.props and this.state and returns JSX. The render() method is needed and is the method that outputs the HTML to the DOM.

### 4. componentDidMount() 

This is called after the component is rendered for the first time. You can perform side effects here, such as fetching data from a remote endpoint.

The componentDidMount() method is called after the component is rendered. This is where you run statements that require that the component is already placed in the DOM.

## 2. Updating

### 1. static getDerivedStateFromProps() 

Similar to mounting, this is called right before rendering when new props are received. It returns an object to update the state, or null to indicate no change is needed. Also at updates, the getDerivedStateFromProps method is called. 

This is the first method that is called when a component gets updated. This is still the natural place to set the state object based on the initial props.

### 2. shouldComponentUpdate() 

This is called before rendering when new props or states are received. It allows you to control if the component should re-render or not. In the shouldComponentUpdate() method you can return a Boolean value that specifies whether React should continue with the rendering or not. The default value is true.

### 3. render() 

Same as in mounting. The render() method is of course called when a component gets updated, it has to re-render the HTML to the DOM, with the new changes.

### 4. getSnapshotBeforeUpdate() 

This is called right before the changes from the virtual DOM are to be reflected in the DOM. It allows you to capture some information from the DOM before it's potentially changed. 

In the getSnapshotBeforeUpdate() method you have access to the props and state before the update, meaning that even after the update, you can check what the values were before the update. 

If the getSnapshotBeforeUpdate() method is present, you should also include the componentDidUpdate() method, otherwise you will get an error.

### 5. componentDidUpdate()

This is called after the component is re-rendered. You can perform side effects here, but remember to compare this.props and this.state with the previous props and state to avoid infinite loops. The componentDidUpdate method is called after the component is updated in the DOM.

## 3. Unmounting

### 1. componentWillUnmount() 

The next phase in the lifecycle is when a component is removed from the DOM, or unmounting as React likes to call it. This is called when the component is about to be removed from the DOM. 

You can perform cleanup here, such as canceling network requests or removing event listeners. The componentWillUnmount method is called when the component is about to be removed from the DOM.

## 4. Error Handling

### 1. static getDerivedStateFromError()

This is called when a child component throws an error during rendering. It allows the component to render a fallback UI.

### 2. componentDidCatch() 

This is called after an error has been thrown by a child component. It's used to log the error information.