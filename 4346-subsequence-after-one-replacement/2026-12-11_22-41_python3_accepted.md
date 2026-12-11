# 4346. Subsequence After One Replacement
  
<br>**Problem:** https://leetcode.com/problems/subsequence-after-one-replacement/<br>

**Difficulty:** Medium<br>
**Topics:** Two Pointers, String<br>
**Language:** python3<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-11 22:41 local time

**Runtime:** 299 ms (beats 40.65099999999986%)
**Memory:** 27.5 MB (beats 43.90259999999997%)


<!-- leetgit:submissionId=2214907158 codeHash=7d913d109e709fdfff84005836962dcfed9a291490bf0e855435496d3d3523e4 notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```python3
class Solution:
    def canMakeSubsequence(self, s: str, t: str) -> bool:
        n, m = len(s), len(t)
        pre = [m + 1] * (n + 1)
        suf = [-1] * (n + 1)

        pre[0] = 0
        k = 0
        for j in range(m):
            if k < n and t[j] == s[k]:
                k += 1
                pre[k] = j + 1

        suf[n] = m
        k = n
        for j in range(m - 1, -1, -1):
            if k > 0 and t[j] == s[k - 1]:
                k -= 1
                suf[k] = j

        return any(pre[p] < suf[p + 1] for p in range(n))
```
