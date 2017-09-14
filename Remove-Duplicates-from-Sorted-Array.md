```ts
var removeDuplicates = function(nums) {
  var length = nums.length;
  var i = 0, j = 1;

  while(i < length && j < length) {
    while(j < length && nums[i] === nums[j]) {
       j++;
    }

    if (j === length) {
      // reach to the end
      // nums[i] would be the last element
      // so current length is i+1
      return i+1;
    }

    if (j-i === 1) {
      // no repeated elements
      i++;
    }
    else {
      nums[++i] = nums[j++];
    }
  }

  return i+1;
}

```