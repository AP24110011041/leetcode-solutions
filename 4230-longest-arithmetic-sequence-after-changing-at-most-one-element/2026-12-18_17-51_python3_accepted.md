# 4230. Longest Arithmetic Sequence After Changing At Most One Element
  
<br>**Problem:** https://leetcode.com/problems/longest-arithmetic-sequence-after-changing-at-most-one-element/<br>

**Difficulty:** Medium<br>
**Topics:** Array, Enumeration<br>
**Language:** python3<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-18 17:51 local time

**Runtime:** 618 ms (beats 45.61359999999989%)
**Memory:** 38.7 MB (beats 24.5611%)


<!-- leetgit:submissionId=2219814636 codeHash=6a18344ccf1055dbdd095ebfe2b5f005a42205fa850d0e40e38fd87a955ce6c4 notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```python3
class Solution:
    def longestArithmetic(self, nums: List[int]) -> int:
        d = [nan, *(b - a for a, b in pairwise(nums)), nan]  # sentinels
        m = len(d)

        left, right = [1] * m, [1] * m
        for j in range(1, m):
            if d[j] == d[j - 1]:
                left[j] = left[j - 1] + 1
        for j in range(m - 2, -1, -1):
            if d[j] == d[j + 1]:
                right[j] = right[j + 1] + 1

        ans = max(left) + 1  # a run and one free difference
        for j in range(1, m - 2):
            s = d[j] + d[j + 1]  # j replaced: both difs become s / 2
            l = left[j - 1] if 2 * d[j - 1] == s else 0
            r = right[j + 2] if 2 * d[j + 2] == s else 0
            ans = max(ans, l + 2 + r)

        return min(ans, len(nums) - 1) + 1
```
