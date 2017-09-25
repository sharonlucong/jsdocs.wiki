The DocumentFragment interface represents **a minimal document object that has no parent**.

A common use for DocumentFragment is to create one, assemble a DOM subtree within it, then append or insert the fragment into the DOM using Node interface methods such as appendChild() or insertBefore()). Doing this moves the fragment's nodes into the DOM, leaving behind an empty DocumentFragment. **Because all of the nodes are inserted into the document at once, only one reflow and render is triggered instead of potentially one for each node inserted if they were inserted separately.**

```html
<ul id="list"></ul>
```

```ts
var frag = document.createDocumentFragment();
var listNode = document.getElementById("list");
// Create numerous list items, add to fragment
for(var x = 0; x < 10; x++) {
	var li = document.createElement("li");
	li.innerHTML = "List item " + x;
	frag.appendChild(li);
}
// Mass-add the fragment nodes to the list
listNode.appendChild(frag);
```