# 4098. Longest Non-Decreasing Subarray After Replacing at Most One Element
  
<br>**Problem:** https://leetcode.com/problems/longest-non-decreasing-subarray-after-replacing-at-most-one-element/<br>

**Difficulty:** Medium<br>
**Topics:** Array, Dynamic Programming<br>
**Language:** python3<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-17 00:50 local time

**Runtime:** 383 ms (beats 73.28679999999969%)
**Memory:** 35.9 MB (beats 20.094699999999925%)


<!-- leetgit:submissionId=2218684434 codeHash=64eba5a8fac3c985d23fac0fab36dbb9a828391b04482312492c181225d3e0a1 notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```python3
class Solution:
    def longestSubarray(self, nums: List[int]) -> int:
        n = len(nums)
        left, right = [1] * n, [1] * n  # the non-decreasing run that ends at i, that starts at i
        for i in range(1, n):
            if nums[i - 1] <= nums[i]:
                left[i] = left[i - 1] + 1
        for i in range(n - 2, -1, -1):
            if nums[i] <= nums[i + 1]:
                right[i] = right[i + 1] + 1

        ans = min(max(left) + 1, n)  # a whole run and one replaced neighbour
        for i in range(1, n - 1):
            if nums[i - 1] <= nums[i + 1]:  # nums[i] replaced: two runs glued together
                ans = max(ans, left[i - 1] + 1 + right[i + 1])

        return ans
```
