# 4264. First Matching Character From Both Ends
  
<br>**Problem:** https://leetcode.com/problems/first-matching-character-from-both-ends/<br>

**Difficulty:** Easy<br>
**Topics:** Two Pointers, String<br>
**Language:** python3<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-05 00:29 local time

**Runtime:** 0 ms (beats 100%)
**Memory:** 19 MB (beats 83.8041%)


<!-- leetgit:submissionId=2209566054 codeHash=2997be0dc8dc4f264350834a9eeff6a170b0903226392b8c5e89d3cff337ba59 notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```python3
class Solution:
    def firstMatchingIndex(self, s: str) -> int:
        n = len(s)
        for i in range(n // 2 + 1):
            if s[i] == s[n - i - 1]:
                return i
        return -1
```
