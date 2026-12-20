# 2227. Sum of Subarray Ranges
  
<br>**Problem:** https://leetcode.com/problems/sum-of-subarray-ranges/<br>

**Difficulty:** Medium<br>
**Topics:** Array, Stack, Monotonic Stack<br>
**Language:** python3<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-20 22:19 local time

**Runtime:** 1278 ms (beats 17.150699999999937%)
**Memory:** 19.1 MB (beats 85.6242%)


<!-- leetgit:submissionId=2221331960 codeHash=4f04a64da841f4060991ddb52c3de2446d7cac06e696d3a217ddccecf57bcd7b notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```python3
class Solution:
    def subArrayRanges(self, nums: list[int]) -> int:
        ans = 0
        for l, first in enumerate(nums):
            lo = hi = first
            for r in range(l + 1, len(nums)):
                lo = min(lo, nums[r])
                hi = max(hi, nums[r])
                ans += hi - lo
        return ans
```
