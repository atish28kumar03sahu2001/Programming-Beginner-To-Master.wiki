# Props & Children In React TypeScript

```tsx
import { Box } from "./Components/Box";
export const App = () => {
  return (
    <>
      <h1>React TypeScript</h1>
      <Box heading={"Hello Maks Void"} value={123456} func1={()=>alert("This Is An React Alert")} func2={(a:string)=>alert(`Value : ${a}`)} >
        {"God Of War"}
      </Box>
    </>
  );
}
```

```tsx
import { ReactNode } from "react";

type PropsType = {
    heading: string,
    value: number,
    func1: () => void,
    func2: (a:string) => void,
    children: ReactNode,
    count?: number,
    count1?:number,
}
export const Box = ({heading, count1 = 145236987, count = 55, value, func1, func2, children}: PropsType) => {
    func1();
    func2("Value Is A")
    return (
        <>
            <h1>React TypeScript Box</h1>
            <p>count value: {count}</p>
            {count1 && <p>count1 value: {count1}</p>}
            <h2>{heading}</h2>
            <p>number is : {value}</p>
            {children}
        </>
    );
}
```

# Generics In React TypeScript

```tsx
import { Box } from "./Components/Box";
export const App = () => {
  return (
    <>
      <h1>React TypeScript</h1>
      <Box name="Username1" mail="Username1@mail.com" />
    </>
  );
}
```

```tsx
type Name = string
export const Box = <T extends Name>({name, mail}:{name: T, mail: string}) => {
    return (
        <>
            <p>Username: {name}</p>
            <p>Usermail: {mail}</p>
        </>
    );
}
```
# Hooks In React TypeScript

## useState Hook

```tsx
import { FormEvent, useState } from "react";
interface Person {
  name: string,
  age: number
}
export const App = () => {
  const [user, setUser] = useState<Person>();
  const SubmitHandler = (e: FormEvent<HTMLFormElement>) => {
    e.preventDefault();
    console.log(user);
  }
  return (
    <>
      <h1>React TypeScript</h1>
      <form onSubmit={SubmitHandler}>
       <input placeholder="Enter Age" type="number" value={user?.age || ""} onChange={(e) => setUser(prev => ({...prev!, age: Number(e.target.value)}))} />
       <input placeholder="Enter Name" type="text" value={user?.name || ""} onChange={(e) => setUser(prev => ({...prev!, name: e.target.value}))} />
       <button type="submit">Submit</button>
      </form>
    </>
  );
}

```
## useEffect Hook
```tsx
import { useEffect, useState } from "react";

interface Data {
  id: number, name: string
}
export const App = () => {
  const [data, setData] = useState<Data[]>([])
  useEffect(() => {
    const fetchData = async () => {
      try {
        const response = await fetch("Link");
        const data: Data[] = await response.json();
        setData(data);
      } catch (error) {
        console.log(error);
      }
    }
    fetchData();
  },[])
  return (
    <>
      <h1>Fetched Data</h1>
      <ul>
        {
          data.map(item => (
            <li key={item.id}>{item.name}</li>
          ))
        }
      </ul>
    </>
  );
}
```