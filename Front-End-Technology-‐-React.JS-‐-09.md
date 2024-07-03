# React Router Concept

React Router V6 is a major upgrade from its previous versions, providing a simplified API and better performance. It's used for handling navigation in React applications, enabling you to define routes and link to different parts of your application. Here are some key features and concepts in React Router V6

1. Routes and Route: Instead of the Switch component in earlier versions, React Router V6 uses the Routes component to define a set of routes and the 

2. Route component for individual routes.

3. Nested Routes: It supports nested routes more intuitively.

4. useNavigate: A hook for programmatic navigation.

5. useParams: A hook to access URL parameters.

6. useLocation: A hook to get the current location object.

7. useMatch: A hook to match the current location to a route.

## Hooks In React Router

1. useNavigate: The useNavigate hook is used for programmatic navigation.

2. useParams: The useParams hook is used to access URL parameters.

3. useLocation: The useLocation hook is used to get the current location object, which includes information about the current URL.

4. useMatch: The useMatch hook is used to match the current URL to a specific path pattern.

```jsx
import React from 'react';
import { BrowserRouter as Router, Routes, Route, Link, useNavigate, useParams, useLocation, useMatch } from 'react-router-dom';

function Home() {
  const navigate = useNavigate();

  return (
    <div>
      <h2>Home</h2>
      <button onClick={() => navigate('/about')}>Go to About</button>
    </div>
  );
}

function About() {
  return <h2>About</h2>;
}

function User() {
  let { userId } = useParams();
  return <h2>User ID: {userId}</h2>;
}

function LocationDisplay() {
  let location = useLocation();
  return <h2>Current location: {location.pathname}</h2>;
}

function MatchDisplay() {
  let match = useMatch('/about');
  return <h2>Is this about page? {match ? 'Yes' : 'No'}</h2>;
}

function App() {
  return (
    <Router>
      <nav>
        <Link to="/">Home</Link> | <Link to="/about">About</Link> | <Link to="/user/123">User</Link>
      </nav>
      <Routes>
        <Route path="/" element={<Home />} />
        <Route path="/about" element={<About />} />
        <Route path="/user/:userId" element={<User />} />
      </Routes>
      <LocationDisplay />
      <MatchDisplay />
    </Router>
  );
}

export default App;
```

### BrowseRouter

BrowserRouter: It uses the HTML5 history API to keep your UI in sync with the URL. It's the parent component that wraps around all the other routing components. It listens for changes to the URL and ensures that the correct component is rendered based on the current URL.

### Router

Router: This is a generic term for the routing component in React Router. BrowserRouter is a type of router, specifically for web applications. There are other types, such as HashRouter (which uses the hash portion of the URL) and MemoryRouter (which keeps the URL in memory, useful for testing).

### Routes

Routes: This component is used to define a group of routes. It contains Route components as its children and matches the current location (URL) with the specified paths to render the corresponding elements.

### Route

Route: This component defines a path and the component that should be rendered when the path matches the current URL. The path prop specifies the URL pattern, and the element prop specifies the component to render.

### Link

Link: This component is used to create navigational links. It renders an anchor (<a>) element and allows you to navigate to different routes defined in your application without causing a full page reload.

## Difference Between `<link>` & `<a>`

### `<Link>` Component

* Usage: Specifically used in React applications for navigation.

* Routing: Works with the React Router library to handle client-side routing without causing a full page reload.

* Benefits

  * Single Page Application (SPA) Behavior: Navigate between components and pages within the app without refreshing the whole page.

  * Performance: Faster navigation because it avoids a full page reload.

  * State Management: Maintains the state of the application across different routes.

  * History: Utilizes the HTML5 history API to keep the UI in sync with the URL.

### `<a>` Tag

* Usage: Standard HTML element for creating hyperlinks.

* Routing: Causes the browser to make a full page request to the specified URL.

* Benefits:

  * Universal: Can be used in any web context, not just within React applications.

  * SEO: Useful for linking to external sites and enhancing SEO.

  * Fallback: Acts as a fallback for environments where JavaScript might be disabled.

## Key Difference

1. Page Reload

   * `<Link>`: Does not cause a full page reload. It uses the React Router to change the URL and render the appropriate component.

   * `<a href="URL">`: Causes a full page to reload, which can be slower and disrupt the user experience.

2. Client-Side Routing

   * `<Link>`: Designed for client-side routing, allowing navigation within a Single Page Application (SPA) without reloading the page.

   * `<a href="URL">`: Standard hyperlink that triggers a new request to the server.

3. State Preservation

   * `<Link>`: Preserves the state of the application when navigating between routes.

   * `<a href="URL">`: State is lost upon navigation since the page is reloaded.

4. SEO & Accessibility

   * `<Link>`: Mostly used for internal navigation within the SPA, enhancing user experience by preventing full reloads.

   * `<a href="URL">`: Important for SEO when linking to external resources or for creating crawlable links that search engines can follow.