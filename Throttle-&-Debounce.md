Throttle & Debounce are 2 different techniques to control how many times we allow a function to be executed over time.

### Debounce
The `Debounce` technique allow us to "group" multiple sequential calls in a single one.
```ts
var debounce = function(func, wait) {
  var timeout;

  return function() {
    var context = this;
    clearTimeout(timeout);

    timeout = setTimeout(function() {
      timeout = null;
      func.apply(context, arguments);
    }, wait);
  }
}
```

use:

```ts
btn.addEventListener('click', debounce(function(){
console.log("hi");
}, 3000))
```


### Throttle
It regulates the flow of the execution. We can determine the maximum number of times a function can be called.
```ts
var throttle = function(func, limit) {
  var wait = false; //initial, not waiting
  return function() {
    var arg = arguments;
    var context = this;
    
    if (!wait) {
      func.apply(context, arguments);
      wait = true;
      setTimeout(function() {
         wait = false;
      }, limit);
    }
  }
}

```
```

