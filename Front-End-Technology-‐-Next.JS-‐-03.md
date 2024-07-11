## Client & Server Component

### Client Components

1. These are components that are rendered on the client's browser.
2. They handle user interactions and updates on the client side.
3. Examples include components that handle form submissions, buttons, or any interactive UI elements.
4. If you want to create a client component just use ‘use client’ with a single quotation at the top of the file and it will work as a Client Component.

### Server Components

1. These are components that are rendered on the server.
2. They handle tasks that don't require user interactions, such as fetching data from a database or API.
3. Examples include components that render static content or pre-fetch data before sending it to the client.
4. By default, all the components or pages that will be created will be Server Component.

## Difference Between Client & Server Components

1. Rendering
    * Client Components are rendered on the user's browser after the initial page load.
    * Server Components are rendered on the server and sent to the client as HTML, which is faster for initial loads.

2. Interactive
    * Client Components handle dynamic interactions (e.g., buttons, forms).
    * Server Components typically handle static content and data fetching.

3. Performance
    * Client Components can slow down the initial load time since the browser has to fetch, parse, and execute JavaScript.
    * Server Components can improve performance by reducing the amount of JavaScript sent to the client and leveraging server-side rendering.

## Allowed & Not Allowed In Client & Server Components

## Client Components

### Allowed

1. Using state and effects (e.g., useState, useEffect).

2. Handling user interactions and events.

3. Fetching data on the client side after the initial load.

### Not Allowed

1. Directly fetching data during the initial render (this should be done server-side).

2. Accessing server-side resources or APIs directly.

## Server Components

### Allowed

1. Fetching data from APIs or databases during the initial render.

2. Using server-side APIs and resources.

3. Rendering static content.

### Not Allowed

1. Using state and effects (e.g., useState, useEffect).

2. Handling user interactions and events directly.

## More About Client & Server Component

### Client Components

Client Components Allowed The Following Things

1. Hooks: useState, useEffect, useReducer, useContext

2. Ref and Layout: useRef, useLayoutEffect, useImperativeHandle

3. Memorization: useMemo, useCallback

4. Custom Hooks: You can create and use custom hooks.

5. Event Handlers: Handling user interactions (e.g., click events, form submissions).

6. Client-Side Routing: Using next/router for client-side navigation.

7. Client-Side Data Fetching: Fetching data after the component has mounted using hooks like useEffect.

### Server Components

Server Components Allow These Following Things

1. Static Generation: getStaticProps, getStaticPaths

2. Server-Side Rendering: getServerSideProps

3. FetchING Data: Fetching data from APIs or databases during the initial render.

4. Server-Side Logic: Using server-side APIs and resources.

## Summary

### Client Components

**Allowed:** useState, useEffect, useReducer, useContext, useRef, useLayoutEffect, useImperativeHandle, useMemo, useCallback, custom hooks, event handlers, client-side routing, client-side data fetching.

**Not Allowed:** Fetching data during the initial render (should be done server-side), accessing server-side resources directly.

Client Components are for interactive UI elements and are rendered on the client. Client Components use state and effects, handle user interactions, and fetch data after the initial load.

### Server Components

**Allowed:** getStaticProps, getStaticPaths, getServerSideProps, fetching data from APIs or databases, server-side logic.

**Not Allowed:** useState, useEffect, useReducer, useContext, useLayoutEffect, client-side logic, handling user interactions directly.

Server Components are for static content and data fetching and are rendered on the server. Server Components fetch data during the initial render, use server-side resources, and render static content.

## Client Component Example

```jsx
'use client';
import { useState } from "react";
const Count = () => {
    const [val, setVal] = useState(0)
    return (
        <>
            <button onClick={() => setVal(val + 1)}>+</button>
            <p>{val}</p>
            <button onClick={() => setVal(val - 1)}>-</button>
        </>
    );
}
export default Count;
```
```jsx
import Count from "./Count";
export default function Home() {
  return (
    <>
      <h1>Welcome To Next.JS Course 2024</h1>
      <Count />
    </>
  );
}
```
## Server Component Example
```jsx
export default function Home() {
  let ar = ["MAKS", "VOID", "LIPUN", "AKS", "LKS"]
  return (
    <>
      <h1>Welcome To Next.JS Course 2024</h1>
      {
        ar.map((value, index) => (
          <div key={index}>
            <p>{value}</p>
          </div>
        ))
      }
    </>
  );
}
```