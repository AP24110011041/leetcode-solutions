# 4330. Minimum Lights to Illuminate a Road
  
<br>**Problem:** https://leetcode.com/problems/minimum-lights-to-illuminate-a-road/<br>

**Difficulty:** Medium<br>
**Topics:** Array, Prefix Sum<br>
**Language:** python3<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-28 22:46 local time

**Runtime:** 315 ms (beats 37.498300000000086%)
**Memory:** 31.4 MB (beats 49.106999999999985%)


<!-- leetgit:submissionId=2226837893 codeHash=979173f1d3b8667e6b5c2adee4ae0b19b36a7395f0088a4a1764f5285f3a6caa notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```python3
class Solution:
    def minLights(self, lights: list[int]) -> int:
        n = len(lights)
        diff = [0] * (n + 1)
        for i in range(n):
            if lights[i] > 0:
                L = max(0, i - lights[i])
                R = min(n - 1, i + lights[i])
                diff[L] += 1
                diff[R + 1] -= 1
        covered = [False] * n
        cur = 0
        for i in range(n):
            cur += diff[i]
            covered[i] = cur > 0
        ans = 0
        i = 0
        while i < n:
            if covered[i]:
                i += 1
                continue
            place = min(n - 1, i + 1)
            ans += 1
            right = min(n - 1, place + 1)
            i = right + 1
        return ans
```
