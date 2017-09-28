```js
function walkTheDOM(node) {
  node = node.firstChild;
  while(node) {
    walkTheDOM(node);
    node = node.nextSibling;
  }
}
```