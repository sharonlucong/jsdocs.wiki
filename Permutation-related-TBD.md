### Permutation
```ts
var permArr = [],
  usedChars = [];

function permute(input) {
  var i, ch;
  for (i = 0; i < input.length; i++) {
    ch = input.splice(i, 1)[0];
    usedChars.push(ch);
    if (input.length == 0) {
      permArr.push(usedChars.slice());
    }
    permute(input);
    input.splice(i, 0, ch);
    usedChars.pop();
  }
  return permArr
};


document.write(JSON.stringify(permute([5, 3, 7, 1])));
```


### next permutation

```
7 2 5 2 3 1
7 2 5 3 1 2
7 2 5 3 2 1
7 3 1 2 2 5
```

其中红色的数字表示next permutation改变原数字的最高位。比如对于725321来说，由于5321由于从最低位到最高位是升序排列，已经达到该四位数字permutation的最大值。这时不得不改变第5位的2来增加数值。如何改变？为了使增量最小，在前4位中比第5位大的数(5, 3)中找一个最小的数，即数字3。用3替换2，而剩下5, 2, 2, 1四个数字要组成最低4位。由于第5位已经从2增加到3，同样为了使增量最小，我们希望剩下的4位数尽可能小。所以将他们从低到高位降序排列即可。总结上面的思考：

1. 从低位向高位（从右向左）找第一个递减的数：s[i]<s[i+1]。如果不存在，则表明该permutation已经最大，next permutation为当前序列的逆序。
2. 在s[i+1:n-1]中找一个j，使s[j]>s[i]>=s[j+1]，swap(s[i], s[j])
3. 将s[i+1:n-1]排序，从低位到高位单调递减。

```ts
/**
 * @param {number[]} nums
 * @return {void} Do not return anything, modify nums in-place instead.
 */
var nextPermutation = function(nums) {
    var cur = nums.length - 2;
    var prev = nums.length - 1;

    while(cur >=0) {
    	while (nums[cur] >= nums[cur+1]) {
    		cur--;
    	}


      
        if (cur >=0 && nums[cur] < nums[cur+1]) {
          while (prev >=cur && nums[prev] <= nums[cur]) {
            prev--;
          }   
          
          var temp = nums[cur];
          nums[cur] = nums[prev];
          nums[prev] = temp;
          console.log(nums);
          
          var tempArr = nums.slice(cur+1, nums.length).reverse();
          console.log("tempArr: " + tempArr);

          nums.splice(cur+1);
          nums.push(...tempArr);

          break;
        }
    }

    if (cur < 0) nums.reverse();
  console.log(nums);
};
```