# 4212. Toggle Light Bulbs
  
<br>**Problem:** https://leetcode.com/problems/toggle-light-bulbs/<br>

**Difficulty:** Easy<br>
**Topics:** Array, Hash Table, Sorting, Simulation<br>
**Language:** python3<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-27 00:51 local time

**Runtime:** 4 ms (beats 54.56670000000001%)
**Memory:** 19.1 MB (beats 87.822%)


<!-- leetgit:submissionId=2225418380 codeHash=e288d559a265a0f3777ba236fa81750a4ab93b469c8bd165faaf3e1b607e88dc notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```python3
class Solution:
    def toggleLightBulbs(self, bulbs: list[int]) -> list[int]:
        cnt = [0] * 101
        for x in bulbs:
            cnt[x] += 1
        ans = []
        for i in range(1, 101):
            if cnt[i] & 1:
                ans.append(i)
        return ans
```
