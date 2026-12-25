# 672. Bulb Switcher II
  
<br>**Problem:** https://leetcode.com/problems/bulb-switcher-ii/<br>

**Difficulty:** Medium<br>
**Topics:** Math, Bit Manipulation, Depth-First Search, Breadth-First Search<br>
**Language:** python3<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-25 19:08 local time

**Runtime:** 0 ms (beats 100%)
**Memory:** 19.1 MB (beats 63.555499999999995%)


<!-- leetgit:submissionId=2224582899 codeHash=85a08e10c2ce4cb0891a62ae038df5fd4bf7e671bfe90f076309d9293f6b3fca notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```python3
class Solution:
    def flipLights(self, n: int, m: int) -> int:
        if m == 0 or n == 0:
            return 1
        if n == 1:
            return 2
        if n == 2:
            return 3 if m == 1 else 4
        if m == 1:
            return 4
        return 7 if m == 2 else 8
```
