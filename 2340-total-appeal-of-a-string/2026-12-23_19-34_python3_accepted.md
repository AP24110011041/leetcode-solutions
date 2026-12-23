# 2340. Total Appeal of A String
  
<br>**Problem:** https://leetcode.com/problems/total-appeal-of-a-string/<br>

**Difficulty:** Hard<br>
**Topics:** Hash Table, String, Dynamic Programming<br>
**Language:** python3<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-23 19:34 local time

**Runtime:** 104 ms (beats 25.756800000000034%)
**Memory:** 19.7 MB (beats 81.43929999999999%)


<!-- leetgit:submissionId=2223345438 codeHash=2b251bc5da740bb5df9ae76fad276a798380cb62fd00e622562637650b6dc132 notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```python3
class Solution:
    def appealSum(self, s: str) -> int:
        n = len(s)
        prev = [-1] * 26
        ans = 0
        for i, ch in enumerate(s):
            c = ord(ch) - 97
            ans += (i - prev[c]) * (n - i)
            prev[c] = i
        return ans
```
