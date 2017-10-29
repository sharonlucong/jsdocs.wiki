```ts
function test(arr, k) {
  var i = 0, j = 0;
  var length = arr.length;
  
  if (k === 0) return arr.slice(0);
  
  var res = [];
  
  while (i < length) {
    var each = [];
    while(j < k && i+j < length) {
      each.push(arr[j+i]);
      j++;
    }
    res.push(each);

    
    i = i+k;
    j = 0;
  }
  
  return res;
}

var arr = [1,2,3,4,5,6];
console.log(test(arr, 7));
```