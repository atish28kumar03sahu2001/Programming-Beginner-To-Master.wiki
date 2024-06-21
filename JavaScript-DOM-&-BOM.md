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

## Select Element Using DOM [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/16e61085b26fb72b9f55f66cb3aa21ef16aac2b2/DOM_BOM/script1.js)

1. **getElementById()**  Selects a single element by its unique ID. A single-element object (or null if no element is found).  Ideal when you know the specific ID of an element.

2. **getElementByClassName()** Selects multiple elements by their class name. A live HTMLCollection of elements. Suitable for selecting elements that share the same class.

3. **getElementByTagName()** Selects multiple elements by their tag name (e.g., div, p). A live HTMLCollection of elements. Useful when you want to select all elements of a specific type.

4. **getElementByName()** Select elements by the value of their name attribute. A live NodeList of elements. Commonly used for form elements with the same name attribute.

5. **querySelector()** Selects the first element that matches a CSS selector. A single-element object (or null if no element is found). Versatile method for selecting the first matching element using any valid CSS selector.

6. **querySelectorAll()** Selects all elements that match a CSS selector. A static NodeList of elements.  Ideal for selecting all elements that match a specific CSS selector.

### Key Difference

1. **Single vs. Multiple Elements** getElementById() and querySelector() select a single element. getElementsByClassName(), getElementsByTagName(), getElementsByName(), and querySelectorAll() select multiple elements.

2. **Return Types** getElementById() and querySelector() return a single element object. getElementsByClassName() and getElementsByTagName() return a live HTMLCollection. getElementsByName() returns a live NodeList. querySelectorAll() returns a static NodeList.

3. **Live vs. Static Collections** getElementsByClassName(), getElementsByTagName(), and getElementsByName() return live collections that automatically update when the document changes. querySelectorAll() returns a static collection that does not update when the document changes.

4. **CSS Selectors** querySelector() and querySelectorAll() can use any valid CSS selector, providing more flexibility. getElementById(), getElementsByClassName(), getElementsByTagName(), and getElementsByName() have specific criteria for selection (ID, class name, tag name, and name attribute, respectively).

## Other DOM Concepts [Click here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/16e61085b26fb72b9f55f66cb3aa21ef16aac2b2/DOM_BOM/script2.js) [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/16e61085b26fb72b9f55f66cb3aa21ef16aac2b2/DOM_BOM/script3.js)

1. Traverse Element

2. Change HTML(Inner HTML) In JS Fetch HTML Element & Change HTML Element 

3. Create & Append Element

4. Insert Before In JS 

5. Remove Child Element In Js

6. Replace Element In JS

7. Insert Adjacent Element In JS

8. Change Attribute & Inline Style Through JS

9. Document Object Model Events

10. Change CSS Class & Width & Height Of Element

11. Remove EventListener

12. Page Load Events DOMContentLoaded & load Event

## Mouse Events In JS [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/cdc0470861de5c515691ede200bc62805f306486/DOM_BOM/index1.html)

1. onclick: This event fires when an element is clicked. It's one of the most commonly used events. Used for handling click actions, like submitting forms, opening links, or triggering JavaScript functions.

2. oncontextmenu: This event fires when the right mouse button is clicked on an element, opening the context menu (the menu that appears when you right-click). Used to create custom context menus or prevent the default context menu from appearing.

3. ondblclick: This event fires when an element is double-clicked. Used for actions that should occur on a double-click, like text editing or zooming in on an image.

4. onmousedown: This event fires when the mouse button is pressed down on an element. Used to handle the start of a mouse interaction, such as starting a drag operation.

5. onmouseup: This event fires when the mouse button is released over an element. Used to handle the end of a mouse interaction, such as completing a drag operation.

6. onmouseover: This event fires when the mouse pointer is moved onto an element. Used for hover effects, such as changing styles or displaying tooltips. 

7. onmouseout: This event fires when the mouse pointer is moved out of an element. Used to revert hover effects or perform actions when the mouse leaves an element.

## Key Events [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/cdc0470861de5c515691ede200bc62805f306486/DOM_BOM/index2.html)

1. keydown Event: The keydown event fires when a key is pressed down. Used to detect when a key is initially pressed. This event is useful for initiating actions as soon as the user presses a key, such as starting a key hold action or handling shortcuts.

2. keyup Event: The keyup event fires when a key is released. Used to detect when a key is released. This event is useful for actions that should occur after the key press is completed, such as validating input or submitting a form.

## Event Bubbling [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/5fa480c33b029b753f2fda6ab0be9d85b670407d/DOM_BOM/Index3.html)

Event bubbling is a type of event propagation where the event starts from the target element and bubbles up to the root element (typically the document or window).

When an event occurs on an element, it first triggers the event handlers on that element. Then the event bubbles up to its parent element, triggering any event handlers on the parent. This process continues until the event reaches the topmost ancestor (usually the document or window).

In the event bubbling model the event starts at the most specific element and then flows upward toward the least specific element(the document or even window.) When you click button click the button, the click event occurs in the following order. Ex: button, div with the id container, body, html, document

## Event Capturing [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/5fa480c33b029b753f2fda6ab0be9d85b670407d/DOM_BOM/index4.html)

Event capturing (also known as event trickling) is a type of event propagation where the event starts from the root element and is captured down to the target element.

The event triggers the root element first. It then moves down the DOM tree, triggering event handlers on each element down to the target element. Finally, the event reaches the target element. 

In the event-capturing model, an event starts at the least specific element and flows downward toward the most specific element. When you click the button, the click event occurs in the following order. Ex: document, html, body, div with id container, button

### Difference Between Event Bubbling & Event Capturing

1. Event Bubbling: Executes from the target element up to the root.

2. Event Capturing: Executes from the root down to the target element.

3. By default, most event listeners are set to use bubbling.

4. event.stopPropagation(): Stops the event from bubbling or capturing further.

5. event.stopImmediatePropagation(): Stops the event from bubbling or capturing and prevents other handlers from executing on the same element.

### preventDefault() [Click Here](https://github.com/atishksahuoff2831/Programming-Beginner-To-Master/blob/5fa480c33b029b753f2fda6ab0be9d85b670407d/DOM_BOM/index5.html)

The preventDefault() method in JavaScript prevents the default action that belongs to the event from being executed. For instance, if a form submission event is triggered, using preventDefault() can stop the form from being submitted to the server. This method is commonly used to override default behaviors such as form submissions, link clicks, or any other HTML element actions.

1. When you need to handle form submissions via JavaScript (e.g., AJAX).

2. When you want to create custom behaviors for links or buttons.

3. When you want to control or block certain default browser actions (e.g., right-click context menu).

4. Using preventDefault() will only stop the default action associated with the event. It does not stop the event from propagating (bubbling or capturing) through the DOM. To stop propagation, use event.stopPropagation().

5. Not all events have default actions. For those that do not, preventDefault() has no effect.

### Browser Object Model (BOM) Window

1. window.innerHeight

2. window.innerWidth

3. window.outerHeight

4. window.outerWidth

5. window.open('https://www.youtube.com/', "YouTube", "height = 500, width = 500");

6. Location Object (location.href, location.pathname, location.protocol, location.port)

7. Screen Object (screen.width, screen.height, screen.colorDepth, screen.orientation)

8. Navigation Object (navigator.appName, navigator.appVersion, navigator.appCodeName, navigator.cookieEnabled, navigator.userAgent, navigator.platform, navigator.javaEnabled())

### Document Objcet

1. document

2. document.domain

3. document.URL

4. document.title

5. document.doctype

6. document.head

7. document.body

8. document.all

9. document.all[10]

10. document.forms

11. document.links

12. document.images