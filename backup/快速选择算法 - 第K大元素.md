+ www.lintcode.com/problem/5/
+ 快速选择排序，其解法建立在快速排序的基础上，逐步缩小需要查找的区间
+ 时间复杂度是 On + On/2 + On/4 ... 平均时间复杂度还是On
+ 注意跳出while循环时的两种情况，一种left与right相邻，一种left与right间隔1

``` python
from typing import (
    List,
)

class Solution:
    """
    @param k: An integer
    @param nums: An array
    @return: the Kth largest element
    """
    def kth_largest_element(self, k: int, nums: List[int]) -> int:
        if not nums or k > len(nums):
            return -1

        target = len(nums) - k # 第k大元素，就是从小到大排序后下标为target的元素
        return self.quick_select(nums, target, 0, len(nums) - 1)

    def quick_select(self, nums, target, start, end):
        if start >= end: # 实际可以为 start == end, 此处写法为保险
            return nums[start]

        mid = (start + end) // 2
        pivot = nums[mid]
        left, right = start, end

        while left <= right:
            while left <= right and nums[left] < pivot: # left指向一个大于等于pivot的数
                left += 1
            while left <= right and nums[right] > pivot: # right指向一个小于等于pivot的数
                right -= 1
            if left <= right: # 当left == right, 跳出循环是left与right间隔为1
                nums[left], nums[right] = nums[right], nums[left]
                left += 1
                right -= 1

        if target <= right: # target在左区间
            return self.quick_select(nums, target, start, right)
        elif target >= left: # target在右区间
            return self.quick_select(nums, target, left, end)
        else: 
            # 如果左右区间都不包含target, 则left, right之间必间隔1，其值即为pivot
            # return self.quick_select(nums, target, right + 1, left - 1)
            # 以上写法也可，此时 right + 1 == left - 1 == target
            return pivot
```