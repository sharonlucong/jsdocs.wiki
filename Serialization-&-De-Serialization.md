### Serialization
树到字符串
```ts
// serialization
// dfs traverse tree
// if it's a leaf or traversed, add a ')'
function serialization(root) {
  var res = root.value;

  if (!root.children) {
    return res;
  }

  root.children.forEach(function(child){
    if (child) {

      res += serialization(child);
    }
  
     res += ")";
  });

  return res;
}
```
### De-serialization
字符串到树
```ts
// de-serialization
// first define node class
// set parent to root at first
// if not ")", create a node, set node to parentMap, set parent to current node
// if ")", get parent node's parent

function Node(value, children) {
  this.value = value;
  this.children = children || [];
}

function deserialization(str) {
  var parent;
  var parentMap = new Map();

  str.forEach(function(char) {
   if (char !== ")") {
    var node = new Node(char);

    if (!parent) {
      parent = node;
    }
    else {
      parentMap.set(node, parent);
      parent.children.push(node);
      parent = node;
    }
   }
   else {
     parent = parentMap.get(parent);
   }
  });

  return parent;
}

```