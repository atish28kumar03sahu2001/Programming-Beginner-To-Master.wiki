## Navigate From One Page To Another Page

To navigate to another page you can use the `<Link></Link>` JSX element in which you will add the path so that in the browser when you click on that Link it will redirect to that page. For adding the path you need an attribute called `href` where you will give the path details of a particular page.

Another way to navigate to any particular page is using `import { useRouter } from "next/navigation";` using this package you can route or navigate to another page there are some methods are there which are play important roles in projects. This package is used in Client Side Components.

For Server-Side Navigation we used `import { redirect } from "next/navigation";` using this package we can redirect to any particular page in our website in the browser.

### Example 01

![image](https://github.com/user-attachments/assets/ee583ca5-96aa-42e2-a141-7cb0f86c8f77)

### Client Side Navigation

![image](https://github.com/user-attachments/assets/228e285a-7ed0-4b62-96f2-dae220ee1eee)

### Server Side Navigation

![image](https://github.com/user-attachments/assets/3acb8d16-903c-4fa8-9ffe-cc921aead382)

The `usePathname` hook is a part of the `next/navigation` package where you can see the path name of any page. The `useSearchParams` hook is a part of the `next/navigation` package where you can see the param value using the `.get()` method.

### Example 01 - Client Component

![image](https://github.com/user-attachments/assets/064f2140-0262-4e1a-bd5f-b50ba40a2302)

In the Server-Side Component, we use the `params` parameter to know the path name in the cmd console. In the Server-Side Component, we use the `searchParams` to find the param value in the cmd console.

### Example 02.1 - Server Component

![image](https://github.com/user-attachments/assets/4f7f1ac6-14ed-4a60-848c-834ee5799ace)

### Example 02.2 - Server Component

![image](https://github.com/user-attachments/assets/e7ceeac4-6a59-4bc0-a800-b488a2305e7e)

### Example 02.3 - Server Component

![image](https://github.com/user-attachments/assets/dcbe6246-9f83-45f4-896d-2a95e9723561)
