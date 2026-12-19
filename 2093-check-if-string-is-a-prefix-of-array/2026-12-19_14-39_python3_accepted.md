# 2093. Check If String Is a Prefix of Array
  
<br>**Problem:** https://leetcode.com/problems/check-if-string-is-a-prefix-of-array/<br>

**Difficulty:** Easy<br>
**Topics:** Array, Two Pointers, String<br>
**Language:** python3<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-19 14:39 local time

**Runtime:** 0 ms (beats 100%)
**Memory:** 19 MB (beats 81.7391%)


<!-- leetgit:submissionId=2220357452 codeHash=4033d9e8b35ce6b52d7c20c38e4e2d481c2aa71004ca06e01b86bb40bb916d76 notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```python3
from typing import List

class Solution:
    def isPrefixString(self, s: str, words: List[str]) -> bool:
        i = 0
        for word in words:
            if len(word) > len(s) - i:
                return False

            for ch in word:
                if s[i] != ch:
                    return False
                i += 1

            if i == len(s):
                return True

        return False
```
