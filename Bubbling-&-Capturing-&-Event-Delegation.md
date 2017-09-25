- Event capturing: The event is first captured by the outermost element and propagated to the inner elements.
- Event bubbling: With bubbling, the event is first captured and handled by the innermost element and then propagated to outer elements.

Often you only want the event to trigger on the element itself, without bothering all its ancestors.
`event.stopPropagation(); `

`e.target` is what triggers the event dispatcher to trigger, event.target is the node from which the event originated

 `e.currentTarget` is what you assigned your listener to.