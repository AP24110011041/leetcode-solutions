# 2184. Check if an Original String Exists Given Two Encoded Strings
  
<br>**Problem:** https://leetcode.com/problems/check-if-an-original-string-exists-given-two-encoded-strings/<br>

**Difficulty:** Hard<br>
**Topics:** String, Dynamic Programming<br>
**Language:** python3<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-21 11:36 local time

**Runtime:** 1196 ms (beats 7.110000000000068%)
**Memory:** 166.8 MB (beats 10.669600000000013%)


<!-- leetgit:submissionId=2221610812 codeHash=47ed14b11cf0cb82a6d712a441abdc0c961fd851648538bcc4a6c171dcbd58a3 notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```python3
from functools import lru_cache

class Solution:
    def possiblyEquals(self, s1: str, s2: str) -> bool:
        n, m = len(s1), len(s2)

        @lru_cache(maxsize=None)
        def dfs(i: int, j: int, d: int) -> bool:
            if i == n and j == m:
                return d == 0

            def expand_a() -> bool:
                num = 0
                k = i
                while k < n and k < i + 3 and s1[k].isdigit():
                    num = num * 10 + int(s1[k])
                    if dfs(k + 1, j, d + num):
                        return True
                    k += 1
                return False

            def expand_b() -> bool:
                num = 0
                k = j
                while k < m and k < j + 3 and s2[k].isdigit():
                    num = num * 10 + int(s2[k])
                    if dfs(i, k + 1, d - num):
                        return True
                    k += 1
                return False

            if d == 0:
                if i < n and s1[i].isdigit():
                    return expand_a()
                if j < m and s2[j].isdigit():
                    return expand_b()
                if i < n and j < m and s1[i] == s2[j]:
                    return dfs(i + 1, j + 1, 0)
                return False
            if d > 0:
                if j < m:
                    if s2[j].isdigit():
                        return expand_b()
                    return dfs(i, j + 1, d - 1)
                return False
            if i < n:
                if s1[i].isdigit():
                    return expand_a()
                return dfs(i + 1, j, d + 1)
            return False

        return dfs(0, 0, 0)
```
