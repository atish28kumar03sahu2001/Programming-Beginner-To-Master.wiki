# Next.JS

## Installation Of Next.JS

1. go to Next.JS Official Website [Click Here](https://nextjs.org/docs)

2. go to the installation section copy the `npx create-next-app@latest` prompt and paste it into the command prompt.

3. after giving the above prompt it will give you some options to choose

4. after that, it will automatically install all the required files, folder structure, and modules.

5. To run the Next.JS project give `npm run dev` in Command Prompt.

## What Is Next JS

Next.js is a react framework for building web applications. Next.js is a popular React framework that allows you to create static, dynamic, and server-rendered web applications. It provides features like server-side rendering, file-based routing, automatic code splitting, and more, to simplify the development of React applications.

Next JS uses React for building user interfaces, but also provides additional features that enable you to build production-ready applications. These features include routing. optimized rendering, data fetching, bounding, compiling, and more. 

You don't need to install additional packages as Next.js provides everything you need. NextJS opinions and conventions should be followed to implement these features. NextJS is a full-stack framework for ReactJS. NextJS solves common problems and makes building React apps easier.

## Why Next JS

The reason behind using Next JS is it simplifies the process of building a web application for production.

1. Routing		
2. API Routes
3. Rendering		
4. Data Fetching
5. Styling		
6. Optimization
7. Development		
8. Production Build

## About React JS

React JS is not feasible to create a fully featured application ready for production. React is a library for building user interfaces responsible only for the view layer of an application. It would help if you made decisions about other features such as routing, data fetching, etc. The react framework for production. The React Framework for Production. 

**Framework** has lots of built-in features that help you solve common problems and clear guidance on using those features. 

**React** You still write React code, build React components, and use React features (props, state, context). NextJS just enhances your react app and adds more features.

**Production** There are certain problems that you will need to solve for almost all production-ready react apps NextJS solves those for you.

**_To create a new Next JS project use “npx create-next-app@latest”. To run the project using “npm run dev”_**

## Next JS Key Features

**Routing** A file-system-based router built on top of Server Components that supports layouts, nested routing, loading states, error handling, and more.

**Rendering** Client-side and Server-side Rendering with Client and Server Components. Further optimized with Static and Dynamic Rendering on the server with Next.js. Streaming on Edge and Node.js runtimes.

**Data Fetching** Simplified data fetching with async/await in Server Components, and an extended fetch API for request memoization, data caching, and revalidation.

**Styling** Support for your preferred styling methods, including CSS Modules, Tailwind CSS, and CSS-in-JS.

**Optimization** Image, Fonts, and Script Optimizations to improve your application's Core Web Vitals and User Experience.

## Next JS Folder Structure

**node_modules** Inside this folder you will see the different types of packages that are used in respective operations and purposes.

**src/app** In this structure inside the src folder there is a folder called app. Inside the app folder, you can `global.css` which is used for styling the page globally. `layout.js` is used to set up the main website UI where we will give the title of the webpage, and a description of the webpage, and there is pre-written code which is connecting to the `page.js`. In the `page.js` user will start the code and write something.

**package.json** In this file you can see the metadata of your Next JS project.

**next.config.mjs** The next.config.mjs file in a Next.js project is a configuration file used to customize various aspects of the Next.js build process and runtime behavior. This file allows you to override default configurations and provide your custom settings. It is written in JavaScript module format (.mjs), which means it can use ES module syntax.