**`Promise`** is a proxy for a value which may be available the future. It is an object which takes a callback to specify what to do after a promise has been resolved or rejected. The main idea is to take callbacks, each one after the resolution of the former and "flatten" the code.

```ts
aAsync()
  .then(bAsync)
  .then(cAsync)
  .done(finish);
```

```ts
var p = new Promise(function(resolve, reject) {
	
	// Do an async task async task and then...

	if(/* good condition */) {
		resolve('Success!');
	}
	else {
		reject('Failure!');
	}
});

p.then(function() { 
	/* do something with the result */
}).catch(function() {
	/* error :( */
})
```

**`Callback`** is a function that is passed to another function. The main issue for callback is `callback hell` (nested functions)

```ts
aAsync(function(){
    return bAsync(function(){
        return cAsync(function(){
            finish()
        })
    })
});
```

**Callbacks are the standard way of handling asynchronous code in JavaScript, but promises are the best way to handle asynchronous code. This is because callbacks make error handling difficult, and lead to ugly nested code.**
