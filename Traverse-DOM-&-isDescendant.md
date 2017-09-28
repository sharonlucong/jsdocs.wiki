- Traverse
```js
function walkTheDOM(node) {
  node = node.firstChild;
  while(node) {
    walkTheDOM(node);
    node = node.nextSibling;
  }
}
```
- isDescendant
```js
function isDescendant(parent, child) {
  var node = child.parentNode;
  while(node != null) {
    if (node === parent) {
      return true;
    }
    node = node.parentNode;
  }
  
  return false;
}
```