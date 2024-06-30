## Higher Order Component (HOC)

A Higher Order Component (HOC) is a pattern in React for reusing component logic. It is a function that takes a component and returns a new component. HOCs are commonly used for tasks like code reuse, logic and bootstrap abstraction, state manipulation, and rendering hijacking. A higher-order component (HOC) is a function that takes a component and returns a new component with additional props or behavior.

```jsx
import React from 'react';

// HOC function
const withLoading = (Component) => {
  return function WithLoadingComponent({ isLoading, ...props }) {
    if (isLoading) return <p>Loading...</p>;
    return <Component {...props} />;
  };
};

// Regular component
const List = ({ items }) => (
  <ul>
    {items.map((item, index) => (
      <li key={index}>{item}</li>
    ))}
  </ul>
);

// Enhanced component with HOC
const ListWithLoading = withLoading(List);

const App = () => {
  const items = ['Apple', 'Banana', 'Cherry'];
  return (
    <div>
      <h1>List of Fruits</h1>
      {/* Pass isLoading prop to control what to render */}
      <ListWithLoading isLoading={false} items={items} />
    </div>
  );
};

export default App;
```

## Pure Components

A Pure Component is a type of component in React that performs a shallow comparison of its props and state to decide whether to re-render. This can improve performance by preventing unnecessary renders. A Pure Component is a class component that implements shouldComponentUpdate with a shallow prop and state comparison to avoid unnecessary re-renders.

```jsx
import React, { PureComponent } from 'react';

// PureComponent class
class MyComponent extends PureComponent {
  render() {
    return <div>{this.props.text}</div>;
  }
}

const App = () => {
  return (
    <div>
      <h1>Pure Component Example</h1>
      <MyComponent text="Hello, World!" />
    </div>
  );
};

export default App;
```

## Stateless Components

Stateless components, also known as functional components, are components that do not manage their state. They receive data through props and render UI based on those props. Stateless components are simpler and easier to test. Stateless Components are functional components that only receive props and render UI.

```jsx
import React from 'react';

// Stateless functional component
const Greeting = ({ name }) => {
  return <h1>Hello, {name}!</h1>;
};

const App = () => {
  return (
    <div>
      <Greeting name="Alice" />
      <Greeting name="Bob" />
    </div>
  );
};

export default App;
```

## Stateful Components

Stateful components are components that manage their state. They use the useState hook (in functional components) or state management in class components to hold and manage data that affects their rendering. Stateful Components manage their state using useState in functional components or this.state and this.setState in class components.

```jsx
import React, { useState } from 'react';

const Counter = () => {
  const [count, setCount] = useState(0);

  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => setCount(count + 1)}>Increment</button>
      <button onClick={() => setCount(count - 1)}>Decrement</button>
    </div>
  );
};

const App = () => {
  return (
    <div>
      <h1>Stateful Component Example</h1>
      <Counter />
    </div>
  );
};

export default App;
```

## Events

Events in React are similar to native DOM events, but they are handled using camelCase syntax. React events are wrapped in a cross-browser wrapper, ensuring compatibility across different browsers. Events in React use camelCase syntax and are handled by passing event handler functions as props.

```jsx
import React from 'react';

const App = () => {
  // Event handler function
  const handleClick = () => {
    alert('Button clicked!');
  };

  return (
    <div>
      <h1>Events Example</h1>
      <button onClick={handleClick}>Click Me</button>
    </div>
  );
};

export default App;
```

## Synthetic Events

Synthetic Events are React's cross-browser wrapper around the browser's native event system. They work identically across all browsers and provide the same interface as the native events. Synthetic Events are React's cross-browser wrapper around the browser's native event system.

```jsx
import React from 'react';

const App = () => {
  // Event handler function with Synthetic Event
  const handleClick = (event) => {
    console.log(event); // SyntheticEvent
    console.log(event.nativeEvent); // Native Event
  };

  return (
    <div>
      <h1>Synthetic Events Example</h1>
      <button onClick={handleClick}>Click Me</button>
    </div>
  );
};

export default App;
```