```ts
/**
 * @param {number[]} nums
 * @return {number}
 */
var maxSubArray = function(nums) {
    if (nums.length < 1) {
        return 0;
    }
    
    var i = 1,
        sum = nums[0],
        max = nums[0];
        
    while(i< nums.length) {
        while (i< nums.length && sum > 0) {    
            sum += nums[i];
            max = Math.max(max,sum);
            i++;        
        }
        if (i < nums.length) {
            sum = nums[i];
            max = Math.max(max, sum);
        } 
        i++;
    }
    
    return max;
};
```