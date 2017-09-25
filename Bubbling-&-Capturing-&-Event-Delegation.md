- Event capturing: The event is first captured by the outermost element and propagated to the inner elements.
- Event bubbling: With bubbling, the event is first captured and handled by the innermost element and then propagated to outer elements.

Often you only want the event to trigger on the element itself, without bothering all its ancestors.
`event.stopPropagation(); `

`e.target` is what triggers the event dispatcher to trigger, event.target is the node from which the event originated

 `e.currentTarget` is what you assigned your listener to.

### Event Delegation
JavaScript event delegation is a simple technique by which you add a single event handler to a parent element in order to avoid having to add event handlers to multiple child elements.

```ts
e.g. document.onclick = function(event){
//IE doesn't pass in the event object
event = event || window.event;
//IE uses srcElement as the target
var target = event.target || event.srcElement;
switch(target.id){
        case "1": **; break;
        case "2": **; break;
        case "3": **; break;
}
}
```