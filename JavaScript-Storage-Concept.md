## Web Storage In JavaScript

Web Storage in JavaScript refers to the mechanisms for storing data on the client side within a web browser. It includes two main types of storage.

### Local Storage [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/a1fadc3070b1c14267f70453f29ee3bce059faa2/JavaScript/JS55.js)

Local Storage provides a way to store data that persists across browser sessions. Data stored in local storage remains until it is explicitly deleted, even if the browser or tab is closed.

Using LocalStorage we can store user preferences, themes, or settings. Caching data for offline use. Persisting user sessions in single-page applications (SPAs).

The Key Characteristics of local storage are Data does not expire. Accessible within the same origin (protocol, hostname, and port). Stores up to around 5-10 MB of data (depending on the browser).

### Session Storage [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/a1fadc3070b1c14267f70453f29ee3bce059faa2/JavaScript/JS56.js)

Session Storage provides a way to store data that is only available for the duration of the page session. This means the data is cleared when the page session ends (i.e. when the page or tab is closed).

Using SessionStorage we can Store temporary data specific to a single page session. Keeping data only for the duration of the session, like form inputs during a multi-step process.

Key Characteristics of session storage are Data is session-specific and only available during the session. Accessible within the same origin and tab. Stores up to around 5-10 MB of data (depending on the browser).

### Cookies [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/a1fadc3070b1c14267f70453f29ee3bce059faa2/JavaScript/JS57.js)

Cookies in JavaScript are small pieces of data that are stored on the client side and sent to the server with every HTTP request. They are typically used for session management, personalization, and tracking.

To create and access cookies in JavaScript, you use the document. Cookie property. This property allows you to read and write cookies as a single string.

**Key Characteristics of Cookies are**

1. Size Limit: Cookies are limited to about 4 KB of data. 

2. Expiration: Cookies can be set to expire at a specific date and time. 

3. Scope: Cookies are associated with a specific domain and path, and can be set to be accessible only through secure connections (HTTPS) or HTTP (making them inaccessible to JavaScript).

## Difference Between Cookie, LocalStorage & SessionStorage

**Cookies**

1. Purpose: Used to store data that needs to be sent to the server with each HTTP request. Commonly used for session management, user preferences, and tracking.

2. Storage Size: Limited to about 4KB per cookie.

3. Lifetime: This can be set to expire at a specific date, when the session ends, or persist for a specified duration.

4. Accessibility:  Accessible via JavaScript and server-side languages. Automatically sent to the server with each HTTP request within the cookie's domain and path.

5. Security: This can be made secure by setting the Secure flag (only sent over HTTPS) and HttpOnly flag (not accessible via JavaScript).

**LocalStorage**

1. Purpose: Used for storing large amounts of data that don't need to be sent to the server with each request. Suitable for persisting user data across sessions.

2. Storage Size: Typically up to 5MB per domain, though this can vary between browsers.

3. Lifetime: Data persists indefinitely until explicitly deleted by the user or via JavaScript.

4. Accessibility: Accessible via JavaScript through the localStorage object. Not sent to the server with requests.

5. Security: Accessible from any script running on the page, so it should not store sensitive information unless it is encrypted.

**SessionStorage**

1. Purpose: Used for storing data that needs to be available for the duration of the page session. Suitable for temporary data that only needs to exist while the user is navigating a particular site.

2. Storage Size: Typically up to 5MB per domain, similar to local storage.

3. Lifetime: Data persists only for the duration of the page session. It is cleared when the page session ends, such as when the tab or browser is closed.

4. Accessibility: Accessible via JavaScript through the sessionStorage object. Not sent to the server with requests.

5. Security: Like local storage, it should not store sensitive information unless it is encrypted.

### Summary

Cookies: Small storage (4KB), sent with every HTTP request, can expire at a specified time, used for session management and user tracking.

Local Storage: Larger storage (5MB), persistent across sessions, not sent with HTTP requests, used for storing long-term data.

Session Storage: Similar size to local storage (5MB), data lasts only for the session duration, is not sent with HTTP requests, used for temporary data.

## JSON (JavaScript Object Notation) [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/a1fadc3070b1c14267f70453f29ee3bce059faa2/JavaScript/JS58.js)

JSON is a text format for storing and transporting data. It is commonly used for API & config files. JSON syntax is derived from javascript object notation syntax:

Data is in name/value pairs, data is separated by commas, curly braces hold objects, and square brackets hold arrays. JSON is language-independent (code for reading and generating JSON exists in many programming languages.). 

Earlier XML was used instead of JSON. JSON is faster in terms of data parsing. JSON is cleaner than XML. JSON is more lightweight than XML. An easy read to read and write.