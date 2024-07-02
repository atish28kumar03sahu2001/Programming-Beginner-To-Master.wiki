## What Is Props Drilling

Props drilling is a term used in React to describe the process where props are passed from one component to another component through intermediary components that do not need the data but only help in passing it along. This can happen when a deeply nested component needs access to a prop that is provided by a parent component higher up in the component tree.

Props drilling can make the code harder to maintain and understand, especially as the component tree grows larger. To avoid props drilling, you can use techniques like React Context or state management libraries like Redux to manage and access shared data without passing it through all levels of the component tree.

As the application grows and the component tree becomes deeper, props drilling can lead to more complex and less maintainable code. To address this, React provides alternative state management solutions like Context API, Redux, or other state management libraries to avoid excessive props drilling.

```jsx
import React from 'react';

// Top-level component
const App = () => {
  const user = {
    name: 'John Doe',
    age: 25,
  };

  return (
    <div>
      <h1>Props Drilling Example</h1>
      <ParentComponent user={user} />
    </div>
  );
};

// Intermediate component (Parent)
const ParentComponent = ({ user }) => {
  return (
    <div>
      <h2>Parent Component</h2>
      <ChildComponent user={user} />
    </div>
  );
};

// Intermediate component (Child)
const ChildComponent = ({ user }) => {
  return (
    <div>
      <h3>Child Component</h3>
      <GrandChildComponent user={user} />
    </div>
  );
};

// Deeply nested component (Grandchild)
const GrandChildComponent = ({ user }) => {
  return (
    <div>
      <h4>Grandchild Component</h4>
      <p>Name: {user.name}</p>
      <p>Age: {user.age}</p>
    </div>
  );
};

export default App;
```

## Difference Between Props Drilling & Context API

### Props Drilling

1. Purpose: Props drilling is the process of passing props from a parent component to deeply nested child components through intermediary components that do not need the data themselves.

2. Use Case: Props drilling is suitable for passing data to a few levels deep in the component tree or when the data is only needed by a few components.

3. Example: In the example provided earlier, the App passes data to ParentComponent, which then passes it to ChildComponent, and finally, ChildComponent passes it to GrandChildComponent.

### Context API

The Context API in React provides a way to pass data through the component tree without having to pass props down manually at every level. This makes it easier to share state across multiple components, especially when they are deeply nested.

1. Purpose: The Context API is a way to share data between components without explicitly passing props through each level of the tree. It provides a way to pass
data through the component tree without having to pass props down manually at
every level.

2. Use Case: Context API is suitable for passing data that is needed by many components at different levels of the component tree, such as theme information, user authentication status, or language preferences.

3. Example: Suppose you have a theme context that provides a theme object to all components in your application. With the Context API, you can create a context provider at the top of your component tree that provides the theme object to all components that need it, without the need for props drilling.

### Steps To Use Context API

1. Create a Context: Use React.createContext() to create a context.
2. Provide the Context: Use a Provider component to make the context available to child components.
3. Consume the Context: Use the useContext hook or Consumer component to access the context value.

### Hooks Related To Context API

1. createContext: Creates a Context object.
2. useContext: A hook to access the context value.
3. Context.Provider: A component that provides the context value to its children.
4. Context.Consumer: A component that subscribes to context changes.

## Context API Example

```jsx
import ReactDOM from 'react-dom/client';

import './index.css';
import App from './App';
import FormProvider from './Components/Context/FormProvider';

const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(<FormProvider><App /></FormProvider>);
```

```jsx
import React from "react";
import Form from "./Components/Form/Form";
import List from "./Components/List/List";
const App = () => {
  return (
    <>
        <Form />
        <List />
    </>
  );
}
export default App;
```

```jsx
import React from "react";
const FormContext = React.createContext(
    {
        AddForm: (Item) => {},
        FItem: [],
    }
)
export default FormContext;
```

```jsx
import React,{useState} from "react";
import FormContext from "./FormContext";
const FormProvider = props => {
    const [FItem, SetFItem] = useState([]);
    const AddForm = (Obj) => {
        console.log("From FormProvider : ",Obj);
        SetFItem([...FItem, Obj]);
    }

    const SendData = {
        AddForm,
        FItem
    }
    return (
        <FormContext.Provider value={SendData}>
            {props.children}
        </FormContext.Provider>
    );
}
export default FormProvider;
```

```jsx
import React, { useContext, useRef } from "react";
import FormContext from "../Context/FormContext";
const Form = () => {
    const ip1 = useRef();
    const ip2 = useRef();

    let FrmCtx = useContext(FormContext);
    const SubmitHandler = (e) => {
        e.preventDefault();
        const ObJ = {
            name: ip1.current.value,
            email: ip2.current.value,
        }
        ip1.current.value = "";
        ip2.current.value = "";
        console.log("Form Data: ",ObJ);
        FrmCtx.AddForm(ObJ);
    }
    return (
        <>
            <form onSubmit={SubmitHandler}>
                <input type="text" ref={ip1} placeholder="name" />
                <input type="text" ref={ip2} placeholder="email" />
                <input type="submit" />
            </form>
        </>
    );
}
export default Form;
```

```jsx
import React, { useContext } from "react";
import FormContext from "../Context/FormContext";
const List = () => {
    let res = useContext(FormContext);
    console.log(res.FItem);
    return(
        <>
            {
                res.FItem.map((item, key)=>(
                    <div key={key}>
                        <p>{item.name}--{item.email}</p>
                    </div>
                ))
            }
        </>
    );
}
export default List;
```

## What Is createContext

createContext is a function provided by React that allows you to create a context object. This context object can then be used to share data between components without explicitly passing props through each level of the tree.

We use createContext in React to create a context object that can be used to share data between components without having to pass props down manually through each level of the component tree.

Context provides a way to pass data through the component tree without having to pass props down manually at every level. This can be useful for passing data that is needed by many components at different levels of the component tree, such as theme information, user authentication status, or language preferences.

Using createContext allows you to create a context object that can be provided by a context provider component at the top of your component tree. This provider component then makes the context available to all components that need it, without the need for props drilling.

## What Is useContext

useContext is a React Hook that allows you to consume a context object created by the createContext function. It provides a way to access the value of the context object within a functional component.

We use useContext to access the value provided by a context provider higher up in the component tree, without the need to pass props through intermediary components that do not need the data.