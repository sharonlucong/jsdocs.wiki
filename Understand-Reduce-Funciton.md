Grammer:
```ts
arr.reduce(callback(accumulator, currentValue[, index[, array]])[, initialValue])
```
1. If the array is empty and no initialValue is provided, TypeError will be thrown. If the array only has one element (regardless of position) and no initialValue is provided, or if initialValue is provided but the array is empty, the solo value will be returned without calling callback.