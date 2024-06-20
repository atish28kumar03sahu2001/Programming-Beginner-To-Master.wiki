## Document Object Model (DOM) & Browser Object Model (BOM)

### Window VS Document

A window is the main container or we can say the global object and any operations related to the entire browser window can be a part of the window object. All the members like objects, methods, or properties if they are the part of window object then we don't refer to the window object. (window, window.location, do in browser console) window has methods, properties, and objects. Ex: settimeout()or setinterval() are the methods.

The window has methods, properties, and objects. Ex: ex: settimeout()or setinterval() are the methods. Where a document is the object or the window and it also has a screen object with properties describing the physical display. We have seen the methods and object of the global object that is a window. But what about the properties of the window objects? Height, inner width, and many more properties of the window object
The document is the DOM is the child of the window object. 

Where in the DOM we need to refer to the document? If we want to use the document object, method, or properties. Where a document is the object of the window and it also has a screen object with properties describing the physical display. The document is just the object of the global object that is the window. Which deals with the document and the HTML elements themselves. In DOM all HTML elements are defined as objects so it will have both property and methods. The document object represents your web page. If you want to access any element in an HTML page you always start with accessing the document object.

### DOM vs BOM

Document Object Model(DOM) is an Application Programming Interface(API) for manipulating HTML and XML documents. (add, remove, and modify parts of the document/HTML). When a web page is loaded the browser creates a "Document Object Model" of the page. In the DOM tree, the DOCUMENT is the root node or Object.

Browser Object Model(BOM), which deals with browser components aside from the document, like history, location, navigator, and screen (as well as some others that vary by browser) or in simple meaning, all the window operations that come under BOM are performed using BOM.

The window object represents a window in the browser. An object of the window is created automatically by the browser. All global javascript objects, functions, and variables with the var keyword automatically become members of the window objects. Global variables are properties of the window object. Global functions are methods of the window object. If you use let and const it will show you undefined for this concept.

## Navigate Through The DOM

1. In DOM all HTML elements are defined as objects. So it will have both property and method The document object represents your web page.

2. If you want to access any elements in an HTML page, you always start with accessing the document object. With the Object Model, JavaScript gets all the power it needs to create dynamic HTML.

## Key Points

1. JS CAN CHANGE ALL THE HTML ELEMENTS IN THE PAGE

2. JS CAN CHANGE ALL THE HTML ATTRIBUTES IN THE PAGE

3. JS CAN CHANGE ALL THE CSS STYLE IN THE PAGE

4. JS CAN REMOVE EXISTING HTML ELEMENTS AND ATTRIBUTES

5. JS CAN ADD NEW HTML ELEMENTS AND ATTRIBUTES

6. JS CAN REACT TO ALL EXISTING HTML EVENTS ON THE PAGE

7. JS CAN CREATE NEW HTML EVENTS IN THE PAGE
