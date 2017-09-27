```js
function hasClass(el, className) {
  if (el.classList)
    return el.classList.contains(className)
  else
    return el.className.search(className) > -1;
}

function addClass(el, className) {
  if (el.classList)
    el.classList.add(className)
  else if (!hasClass(el, className)) el.className += " " + className
}

function removeClass(el, className) {
  if (el.classList)
    el.classList.remove(className)
  else if (hasClass(el, className)) {
    var reg = new RegExp('(\\s|^)' + className + '(\\s|$)') // might be wrong
    el.className=el.className.replace(reg, ' ')
  }
}
```