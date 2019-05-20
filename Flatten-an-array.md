```ts
  function flattenArr(arr) {
    var res = [];
    for (var i = 0; i < arr.length; i++) {
      if (Array.isArray(arr[i])) {
        res = res.concat(flattenArr(arr[i]));
      } else {
        res.push(arr[i]);
      }
    }
    return res;
  }
```

