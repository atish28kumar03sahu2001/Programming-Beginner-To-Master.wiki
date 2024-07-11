## Default Page Route

Page routes are defined based on the file structure within the pages directory. The pages directory is special in a Next.js project where you place your React components that represent your pages. The file name of each component corresponds to the route for that page.

```jsx
export default function page() {
    return (
        <>
            <h1>Welcome To Account/page.js Page</h1>
        </>
    );
}
```
In the above code first, I create an Account folder, and inside the Account folder, I create a page.jsx file. So in the browser when the user can go to “/Account” the user can able to see the page.jsx output in the browser.

```jsx
export default function page(){
    return(
        <>
            <h1>Welcome To Products/page.js Page</h1>
        </>
    );
}
```
In the above code first, I create an Account folder, and inside the Products folder, I create a page.jsx file. So in the browser when the user can go to “/Products” the user can able to see the page.jsx output in the browser.

## Nested Routes

You can create nested routes by organizing your files into subdirectories within the pages directory. For example, pages/products/index.js would correspond to the route /products.

![image](https://github.com/kumar28sahu03atish01/Programming-Beginner-To-Master/assets/160933920/235bce20-4007-4879-b1a2-f0be64cfb355)

## Dynamic Routes

Next.js allows you to create dynamic routes using square brackets ([]) in the file name. For example, pages/products/[id].js would match routes like /products/1, /products/2, etc. The dynamic segment (id in this case) can be accessed in the page component using the useRouter hook.

![image](https://github.com/kumar28sahu03atish01/Programming-Beginner-To-Master/assets/160933920/51f41365-47b1-4fe0-90a9-59ad69e52cef)

## Catch All Routes

In Next.js, you can create a catch-all route using the [...slug].js file naming convention. This allows you to create dynamic routes that match any number of path segments. Here's how you can set up a catch-all route.

![image](https://github.com/kumar28sahu03atish01/Programming-Beginner-To-Master/assets/160933920/5ffb7d79-7077-4d50-ae9e-df46b067a861)
