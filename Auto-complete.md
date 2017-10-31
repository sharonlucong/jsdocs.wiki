方法一：datalist
```html
<input type="text" id="ajax" list="json-datalist" placeholder="e.g. datalist">
<datalist id="json-datalist">
  <option value="HTML">
  <option value="CSS">
  <option value="JavaScript">
  <option value="Java">
  <option value="Ruby">
  <option value="PHP">
  <option value="Go">
  <option value="Erlang">
  <option value="Python">
  <option value="C">
  <option value="C#">
  <option value="C++">
</datalist>
```

方法二：
```html
<input type="text" onkeyup="changeInput(this.value)">
<div id="result"></div>
``` 
```js
var people = ['test1', 'est1', 'st1', 't1'];

function matchPeople(input) {
return people.filter(function(person){
  if (person.match(input)){
    return person;
  }
});
}

function changeInput(val) {
  var autoCompleteResult = matchPeople(val);
  document.getElementById("result").value = autoCompleteResult;
}
```