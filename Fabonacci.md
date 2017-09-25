- 方法一：最简单的递归
```js
function fabonacci(n) {
  if (n === 0) {
    return 0;
  }
  if (n === 1) {
    return 1;
  }
  return fabonacci(n-1) + fabonacci(n-2);
}
```

缺陷：计算过的数字值被重复计算，可以采取缓存的方式，将计算过的结果保存起来

- 方法二： Cache
```js
var cache = {
 0: 0,
 1: 1
};

function fibonacci(n) {
  if (typeof cache[n] === 'number') {
    return cache[n];
  }

  cache[n] = fibonacci(n - 1) + fibonacci(n - 2);
  return cache[n];
}

```

缺陷：空间消耗大

- 方法三：尾递归
- 方法四：循环