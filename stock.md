股票1
1. 设两个指针， prev, cur, 差值diff
2. 
```ts
if (arr[cur] < arr[prev]) {
  prev = cur;
}
```
3. 
```
if (arr[cur] - arr[prev] > diff) {
  diff = arr[cur] - arr[prev];
}
```

股票2
1. 设两个指针， prev, cur, 差值diff，结果sum
2.
```ts
if (arr[cur] - arr[prev] > diff) {
  diff = arr[cur] - arr[prev] > diff;
}
```
3.
```ts
if (arr[cur] - arr[prev] < diff) {
  prev = cur;
}
```
4.
```ts
if (prev === cur || cur === prices.length) {
  sum+=diff;
  diff = 0;
}
```