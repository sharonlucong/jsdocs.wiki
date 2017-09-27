```
onchange	An HTML element has been changed
onclick	        The user clicks an HTML element
onmouseover	The user moves the mouse over an HTML element
onmouseout	The user moves the mouse away from an HTML element
onkeydown	The user pushes a keyboard key
onload	        The browser has finished loading the page
```

Example Use:
```html
<button onclick="displayDate()">The time is?</button>
Try it Yourself »
```

---

```js
element.addEventListener(event, function, useCapture);
```

- The first parameter is the type of the event (like "click" or "mousedown").

- The second parameter is the function we want to call when the event occurs.

- The third parameter is a boolean value specifying whether to use event bubbling or event capturing. This parameter is optional. 
  - true: The event handler is executed in the capturing phase
  - false: Default. The event handler is executed in the bubbling phase