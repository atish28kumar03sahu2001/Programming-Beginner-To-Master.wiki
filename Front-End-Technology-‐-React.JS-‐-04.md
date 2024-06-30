## Props (Properties)

Props are short for properties. They are read-only inputs passed from a parent component to a child component. Props allow data to be passed between components in a React application, facilitating reusability and component composition.

**Key Points**

1. Props are passed to the child component in a way similar to HTML attributes.
2. Props are immutable, meaning they cannot be changed by the child component.
3. Props are used to configure a component when it is created.
4. They can be any JavaScript data type, including arrays, objects, functions, and JSX.

```jsx
// Parent Component
function App() {
  return (
    <div>
      <Greeting name="Atish" />
    </div>
  );
}

// Child Component
function Greeting(props) {
  return <h1>Hello, {props.name}!</h1>;
}
```
## Key

Keys are unique identifiers used by React to track which items have changed, been added, or removed in lists of elements. Keys help improve the performance of the application by giving React a way to identify elements efficiently during the reconciliation process.

**Key Points**

1. Keys should be unique among siblings.
2. They help React identify which elements have changed.
3. A key is a special string attribute you need to include when creating lists of elements.
4. Using an index as a key can lead to performance issues and rendering problems if the list order changes.

```jsx
function ItemList() {
  const items = ['Apple', 'Banana', 'Cherry'];
  return (
    <ul>
      {items.map((item, index) => (
        <li key={index}>{item}</li>
      ))}
    </ul>
  );
}
```

## State

State is a built-in React object used to contain data or information about the component. Unlike props, the state is local to the component and can be changed or updated within the component. When the state changes, the component re-renders to reflect the new state.

**Key Points**

1. State is managed within the component.
2. State can change over time, usually as a result of user actions or network responses.
3. Changing the state triggers a re-render of the component.
4. State is initialized in the component constructor or using the useState hook in functional components.

```jsx
import React, { useState } from 'react';

function Counter() {
  // Declare a state variable named "count" with an initial value of 0
  const [count, setCount] = useState(0);

  return (
    <div>
      <p>You clicked {count} times</p>
      <button onClick={() => setCount(count + 1)}>
        Click me
      </button>
    </div>
  );
}
```

## Debouncing

Debouncing ensures that a function is only executed once after a certain period has passed since the last time it was invoked. It is particularly useful for scenarios like search input where you want to wait for the user to stop typing before sending a request.

```jsx
// utils/debounce.js
export function debounce(func, delay) {
  let timeoutId;
  return (...args) => {
    clearTimeout(timeoutId);
    timeoutId = setTimeout(() => {
      func.apply(this, args);
    }, delay);
  };
}
```

```jsx
// components/DebouncedInput.js
import React, { useCallback, useState } from 'react';
import { debounce } from '../utils/debounce';

const DebouncedInput = ({ onChange }) => {
  const [inputValue, setInputValue] = useState('');

  const debouncedChangeHandler = useCallback(debounce(onChange, 300), []);

  const handleChange = (event) => {
    setInputValue(event.target.value);
    debouncedChangeHandler(event.target.value);
  };

  return (
    <input
      type="text"
      value={inputValue}
      onChange={handleChange}
      placeholder="Type something..."
    />
  );
};

export default DebouncedInput;
```

```jsx
// App.js
import React from 'react';
import DebouncedInput from './components/DebouncedInput';

const App = () => {
  const handleInputChange = (value) => {
    console.log('Input Value:', value);
    // Perform a search or any other action
  };

  return (
    <div>
      <h1>Debounced Input</h1>
      <DebouncedInput onChange={handleInputChange} />
    </div>
  );
};

export default App;
```

## Throttling

Throttling ensures that a function is executed at most once in a specified time interval. It is useful for scenarios like window resizing or scrolling where you want to limit the frequency of function execution.

```jsx
// utils/throttle.js
export function throttle(func, limit) {
  let lastFunc;
  let lastRan;
  return (...args) => {
    if (!lastRan) {
      func.apply(this, args);
      lastRan = Date.now();
    } else {
      clearTimeout(lastFunc);
      lastFunc = setTimeout(() => {
        if (Date.now() - lastRan >= limit) {
          func.apply(this, args);
          lastRan = Date.now();
        }
      }, limit - (Date.now() - lastRan));
    }
  };
}
```
```jsx
// components/ThrottledScroll.js
import React, { useEffect } from 'react';
import { throttle } from '../utils/throttle';

const ThrottledScroll = () => {
  useEffect(() => {
    const handleScroll = throttle(() => {
      console.log('Scroll event fired!');
    }, 1000);

    window.addEventListener('scroll', handleScroll);

    return () => {
      window.removeEventListener('scroll', handleScroll);
    };
  }, []);

  return (
    <div style={{ height: '200vh' }}>
      <h1>Scroll down to see the throttled scroll event in action.</h1>
    </div>
  );
};

export default ThrottledScroll;
```

```jsx
// App.js
import React from 'react';
import ThrottledScroll from './components/ThrottledScroll';

const App = () => {
  return (
    <div>
      <h1>Throttled Scroll</h1>
      <ThrottledScroll />
    </div>
  );
};

export default App;
```

# **_Debouncing Limits the rate at which a function is executed to once after a specified delay. Throttling Limits the rate at which a function is executed to at most once in a specified time interval._**