#### Difference between `decodeURIComponent` and `decodeURI`
decodeURIComponent will decode URI special markers such as &, ?, #, etc, decodeURI will not.
Example:
- `encodeURIComponent("&")` returns "%26".
- `decodeURIComponent("%26")` returns "&".
- `encodeURI("&")` returns "&".
- `decodeURI("%26")` returns "%26".

#### Using Regular Expression in JS
- `match()` takes a regular expression and returns an array of all the matching strings. If there's no match, returns `false`
```js
    var str = "The rain in SPAIN stays mainly in the plain"; 
    var res = str.match(/ain/g); // [ain, ain, ain];
```
- `replace()` replace matches to a given regular expression
```js
theString = theString.replace(/cie/gi,"cei");
```
- `search()` is similar to `indexOf()`, searches the string for the first match and returns the position.
```js
var theString = "test1 Test2 TEST3";
theString.search(/Test[0-9]+/); // 6
```

---
#### Parse URL

`http://www.example.com?q1=v1&q2=v2`
```js
function parseUrl(url) {
  var decodedUrl = decodeURI(url);
  var arr = decodedUrl.split("?");
  var queryString = arr && arr[1];
  var res = {};

  if (queryString) {
    var queryParts = queryString.split("&");
    
    queryParts.forEach(function(queryPart) {
      var parsed = queryPart.split("=");
      res[parsed[0]] = parsed[1];      
    });
  }

  return res;
}
```
- if there is fragments, like `http://www.example.com?q1=v1&q2=v2#bla`, we could remove the fragments first.
```js
var validString = url.replace(/#.*/, "");
```

- if the url is like `http://www.example.com?q1=v1&q1=v3&q2=v2`
```js
function parseUrl(url) {
  var decodedUrl = decodeURI(url);
  var arr = decodedUrl.split("?");
  var queryString = arr && arr[1];
  var res = {};

  if (queryString) {
    var queryParts = queryString.split("&");
    
    queryParts.forEach(function(queryPart) {
      var parsed = queryPart.split("=");

      if (res[parsed[0]] != undefined) {
        if (!Array.isArray(res[parsed[0]])) {
          res[parsed[0]] = [res[parsed[0]]];
        }
        res[parsed[0]].push(parsed[1]);
      }
      else {
        res[parsed[0]] = parsed[1];
      }
    });
  }

  return res;
}
```