# 3765. Minimum Cost to Divide Array Into Subarrays
  
<br>**Problem:** https://leetcode.com/problems/minimum-cost-to-divide-array-into-subarrays/<br>

**Difficulty:** Hard<br>
**Topics:** Array, Dynamic Programming, Prefix Sum, Li Chao Tree<br>
**Language:** python3<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-18 17:46 local time

**Runtime:** 1210 ms (beats 48.97999999999998%)
**Memory:** 19.6 MB (beats 39.79590000000001%)


<!-- leetgit:submissionId=2219812593 codeHash=80a75ebe8b2bca307f579ca309912dd3a6cf349def21079c5b682af9d80bbacd notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```python3
from typing import List

class Solution:
    def minimumCost(self, nums: List[int], cost: List[int], k: int) -> int:
        n = len(nums)
        P = [0] * (n + 1)
        C = [0] * (n + 1)

        for i in range(n):
            P[i + 1] = P[i] + nums[i]
            C[i + 1] = C[i] + cost[i]

        dp = [0] + [float("inf")] * n

        for l in range(n):
            base = dp[l] + k * (C[n] - C[l])
            for r in range(l + 1, n + 1):
                candidate = base + P[r] * (C[r] - C[l])
                if candidate < dp[r]:
                    dp[r] = candidate

        return dp[n]
```
