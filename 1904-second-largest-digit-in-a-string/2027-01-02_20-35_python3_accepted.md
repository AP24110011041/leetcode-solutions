# 1904. Second Largest Digit in a String
  
<br>**Problem:** https://leetcode.com/problems/second-largest-digit-in-a-string/<br>

**Difficulty:** Easy<br>
**Topics:** Hash Table, String<br>
**Language:** python3<br>
**Status:** Accepted<br>
**Submitted:** 2027-01-02 20:35 local time

**Runtime:** 3 ms (beats 61.2756%)
**Memory:** 19.4 MB (beats 17.160199999999975%)


<!-- leetgit:submissionId=2230387720 codeHash=43d67adbe941ad8f9be78d657942fdfd575f6d0bd29e9176e8559f3905ec9b54 notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```python3
class Solution:
    def secondHighest(self, s: str) -> int:
        first = second = -1
        for c in s:
            if c.isdigit():
                d = int(c)
                if d > first:
                    second = first
                    first = d
                elif d < first and d > second:
                    second = d
        return second
```
