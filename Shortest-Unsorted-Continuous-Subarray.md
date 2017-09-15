```ts
/**
 * @param {number[]} nums
 * @return {number}
 */
var findUnsortedSubarray = function(nums) {
    var len = nums.length;
    var max = nums[0];
    var min = nums[len-1];
    var beg = -1;
    var end = -2;

    for (var i = 1; i < len; i++) {
      max = Math.max(max, nums[i]);
      min = Math.min(min, nums[len-1-i]);
      if (nums[i] < max) end = i;
      if (nums[len-1-i] > min) begin = len-1-i;
    }

    return end - beg + 1;
};
```