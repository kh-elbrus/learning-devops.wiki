![image](https://user-images.githubusercontent.com/32587640/164424123-13a6c75e-1fea-400d-94bd-34da469a36a1.png)

## Python 

Binary search in array 

```py
class Solution:
    def search(self, nums: List[int], target: int) -> int:
        left: int = 0 
        right: int = len(nums)-1 
            
        while right >= left:
            mid: int = (left + right) // 2 
            
            if target == nums[mid]:
                return mid
            elif target < nums[mid]:
                right = mid - 1
            else: 
                left = mid + 1 
                
        return -1 
```