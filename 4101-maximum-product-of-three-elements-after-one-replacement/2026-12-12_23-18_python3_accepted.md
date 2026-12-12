# 4101. Maximum Product of Three Elements After One Replacement
  
<br>**Problem:** https://leetcode.com/problems/maximum-product-of-three-elements-after-one-replacement/<br>

**Difficulty:** Medium<br>
**Topics:** Array, Math, Greedy, Sorting<br>
**Language:** python3<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-12 23:18 local time

**Runtime:** 34 ms (beats 88.97639999999998%)
**Memory:** 31.8 MB (beats 77.9528%)


<!-- leetgit:submissionId=2215602050 codeHash=08b8495c46ce84c671d2a7f860302904fa868343df929de6d3dcd6c4ef6ef595 notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```python3
class Solution:
    def maxProduct(self, nums: List[int]) -> int:
        a = b = 0  # the largest and the second largest |x|
        for x in map(abs, nums):
            if x > a:
                a, b = x, a
            elif x > b:
                b = x
        return a * b * 10**5
```
