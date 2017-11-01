```js
async function printFiles () {
  const files = await getFilePaths();

  for (let file of files) {
    const contents = await fs.readFile(file, 'utf8');
    console.log(contents);
  }
}
```
If you want to read the files in parallel, you cannot use forEach indeed. Each of the the async callback function calls does return a promise, but you're throwing them away instead of awaiting them. Just use map instead, and you can await the array of promises that you'll get with Promise.all:
```js
async function printFiles () {
  const files = await getFilePaths();

  await Promise.all(files.map(async (file) => {
    const contents = await fs.readFile(file, 'utf8')
    console.log(contents)
  }));
}
```

```js
(async function loop() {
    for (let i = 0; i <= 10; i++) {
        await new Promise(resolve => setTimeout(resolve, Math.random() * 1000));
        console.log(i);
    }
})();
```

---

```js
function asynchFunc(n, fn) {
    setTimeout(fn, n);
}

function processItems(items) {
    var i = 0,
        length = items.length,
        fn = function() {
            if(i < length) {
                console.log(items[i]);
                asynchFunc(items[i], fn);
                i++;
            }
        };
    
    fn();
}

processItems([1000,2000,3000,4000,5000]);
```

---

If `asyncFunc` returns a promise
```js
function processItems(items) {
  return items.reduce((promise, item) => {
    return promise.then(() => asyncFunc(item));
  }, Promise.resolve());
}
```

---

```js
var jobs = [11, 12, 14, 15];
function doTheJob() {
    if (jobs.length === 0) {
        alert('All jobs are done now.');
        complete();
        return;
    }

    var job_Id = jobs.pop();
    $.ajax({
        url: "/DoTheJob",
        complete: function () {
            doTheJob();
        }
    });
};
```