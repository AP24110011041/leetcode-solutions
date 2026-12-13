# 1954. Replace All Digits with Characters
  
<br>**Problem:** https://leetcode.com/problems/replace-all-digits-with-characters/<br>

**Difficulty:** Easy<br>
**Topics:** String<br>
**Language:** python3<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-13 17:59 local time

**Runtime:** 0 ms (beats 100%)
**Memory:** 19.1 MB (beats 62.367900000000006%)


<!-- leetgit:submissionId=2216134224 codeHash=9e737fb9118f2cf315518d724f0aec5a7d5f88386f217aeb34d93a3b77124556 notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```python3
class Solution:
    def replaceDigits(self, s: str) -> str:
        b = bytearray(s, 'ascii')
        for i in range(1, len(b), 2):
            b[i] += b[i - 1] - 48
        return b.decode()
```
