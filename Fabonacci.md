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
递归每次只有一个分支，且每次递归都把结果算出来了，函数中n是递归的剩余次数，ret1是第m个数，ret2是第m个数和前一个数的和
```js
function fibonacci(n, ret1 ＝ 1, ret2 ＝ 1) {
    if (n <= 0) {
      return 0;
    }
    else if (n === 1) {
      return res1;
    }
    return fibonacci(n - 1, ret2, ret1 + ret2);
}
```
- 方法四：循环
```js
function fibo(n) {
  if (n <= 0) {
    return 0;
  }

  if (n === 1) {
    return 1;
  }

  let x = 0;
  ley y = 1;
  let sum = 0;

  for (var i=0; i<=n; i++) {
    sum = x+y;
    x = y;
    y = sum;
  }

  return sum;
}
```