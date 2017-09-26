思路：
使用二分查找，
- If start element is not bigger (<=) than the middle one (ascending)
  - if target is in between, end = mid - 1
  - else start = mid+1
- else if start element is bigger than the middle one (middle - end is ascending)
  - if target is in (mid, end] , start = mid + 1
  - else end = mid - 1

```js
var search = function(nums, target) {
    if (nums.length === 0) return -1;
    
    var start = 0;
    var end = nums.length-1;
    
    while (start <= end) {
        var mid = Math.floor((start + end) / 2);
        if (target === nums[mid]) {
            return mid;
        }
        if (nums[start] <= nums[mid]) {
            if (target >= nums[start] && target < nums[mid]) {
                end = mid -1;
            }
            else {
                start = mid + 1;
            }
        }
        else {
            if (target > nums[mid] && target <= nums[end]) {
                start = mid+1;
            }
            else {
                end = mid - 1;
            }
        }
    }
    
    return -1;
};
```

如果数组里有重复元素
```js
var search = function(nums, target) {
    if (nums.length === 0) return -1;
    
    var start = 0;
    var end = nums.length-1;
    
    while (start <= end) {
        var mid = Math.floor((start + end) / 2);
        if (target === nums[mid]) {
            return mid;
        }
        if (nums[start] < nums[mid]) {
            if (target >= nums[start] && target < nums[mid]) {
                end = mid -1;
            }
            else {
                start = mid + 1;
            }
        }
        else if (nums[start] > nums[mid]){
            if (target > nums[mid] && target <= nums[end]) {
                start = mid+1;
            }
            else {
                end = mid - 1;
            }
        }
        else {
          start++; //不同的地方
        }
    }
    
    return -1;
};
```