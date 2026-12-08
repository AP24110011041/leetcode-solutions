# 2342. Minimum Average Difference
  
<br>**Problem:** https://leetcode.com/problems/minimum-average-difference/<br>

**Difficulty:** Medium<br>
**Topics:** Array, Prefix Sum<br>
**Language:** python3<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-09 01:17 local time

**Runtime:** 125 ms (beats 72.892%)
**Memory:** 29.2 MB (beats 92.7711%)


<!-- leetgit:submissionId=2212658261 codeHash=e6a00d59e341d01c1b5a4ddf67c6c3c0998b8812a3f9c27269303f8b4aaab307 notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```python3
class Solution:
    def minimumAverageDifference(self, nums: list[int]) -> int:
        n, total = len(nums), sum(nums)
        left, best, ans = 0, inf, 0
        for i, x in enumerate(nums):
            left += x
            diff = abs(left // (i + 1) - (total - left) // max(n - i - 1, 1))  # nothing on the right: 0 // 1 = 0
            if diff < best:
                best, ans = diff, i
        return ans
```
