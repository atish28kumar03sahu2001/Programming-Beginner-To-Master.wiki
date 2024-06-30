React Hooks and why were they introduced?
useState, useEffect, useRef, controlled & Uncontrolled component, useCallback, useMemo, useReducer, Context API, Router, Redux, Redux Tool Kit

## React Hooks Why & Where They Introduced?

React Hooks are functions that let you use state and other React features in functional components. They were introduced in React 16.8 to address several issues with class components, making it easier to reuse logic across components, manage component state, and improve code readability.

Before Hooks, functional components were stateless and couldn't hold their state or lifecycle methods. To add state or lifecycle methods, developers had to convert them into class components, which could lead to complex and hard-to-maintain code, especially for components that needed both UI logic and lifecycle methods.

Hooks allow developers to use state and other React features in functional components without the need for classes. They provide a more direct way to use React concepts like state, context, refs, and lifecycle methods, simplifying component logic and making it easier to understand and maintain.

## What are state variables in react ? How are they different from normal variables? How do we decide when to use states and when to use normal variables?

State variables in React are used to manage the internal state of a component. They are different from normal variables in that they are used to store and update data that affects the component's rendering. State variables are declared using the useState() hook and should be used when the data needs to be changed dynamically and affect the component's UI.

**When To Use State Variable**

1. When the data needs to be changed dynamically based on user interactions or other factors.

2. When the data is local to a component and does not need to be shared with other components.

**When to use normal variables**

1. When the data does not change and does not affect the component's rendering.

2. When the data is passed down from parent components as props.