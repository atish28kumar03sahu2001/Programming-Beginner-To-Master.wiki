# Context API With React TypeScript

```tsx
import { ReactNode, createContext, useState } from "react";
import { Box } from "./Components/Box";
```

```tsx
type ThemeType = "light" | "dark";
interface ThemeContextType {
  theme: ThemeType;
  toggleTheme: () => void;
}
export const ThemeContext = createContext<ThemeContextType>({
  theme: "light",
  toggleTheme: () => {},
})
```

```tsx
const ThemeProvider = ({children}:{children:ReactNode}) => {
  const [theme, setTheme] = useState<ThemeType>("light");
  const toggleTheme = () => {
    setTheme(prev => prev ==="light" ? "dark" : "light")
  }
  return (
    <ThemeContext.Provider value={{theme, toggleTheme}}>
    {children}
  </ThemeContext.Provider>
  );
}
```
```tsx
export const App = () => {
  return (
    <>
      <ThemeProvider>
      <div>Hello React TypeScript</div>
      <Box />
      </ThemeProvider>
    </>
  );
}
```

```tsx
import { useContext } from "react";
import { ThemeContext } from "../App";

export const Box = () => {
    const {theme, toggleTheme} = useContext(ThemeContext);
    return (
        <>
            <div className="boxd" style={{
                backgroundColor: theme === "dark" ? "black" : "white", 
                color: theme === "dark" ? "white" : "black", 
            }}>
                <h1>This Is Heading1</h1>
                <button onClick={toggleTheme}>Change Theme</button>
            </div>
        </>
    ); 
}
```
