### CommonJS
CommonJS specifies that you need to have a `require()` to fetch dependencies, a `exports` variable to export module contents.

```ts
//foo.js
module.exports = 'This is a string';
```

```ts
//bar.js
var foo = require('./foo');
assert.equal(foo, 'This is a string');
```

Most famous use is `Node.js`

### AMD (supports asynchronous loading of module dependencies)
It is designed to suit the browser environment. In AMD, there is a `define()` function that allows the module to declare its dependencies before being loaded.

```ts
//Calling define with module ID, dependency array, and factory function
define('myModule', ['dep1', 'dep2'], function (dep1, dep2) {

    //Define the module value by returning a value.
    return function () {};
});
```

Famous uses are `Require.js`, `Dojo`