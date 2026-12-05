# 3860. Resulting String After Adjacent Removals
  
<br>**Problem:** https://leetcode.com/problems/resulting-string-after-adjacent-removals/<br>

**Difficulty:** Medium<br>
**Topics:** String, Stack, Simulation<br>
**Language:** python3<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-06 00:05 local time

**Runtime:** 332 ms (beats 99.1736%)
**Memory:** 21 MB (beats 54.5456%)


<!-- leetgit:submissionId=2210282661 codeHash=ac63fbd838e43b3921d9a3b001c862c54035db77616be5a4896ee4ce5ac5ee7f notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```python3
# the two neighbours of every letter
near = {ch: {ascii_lowercase[i - 1], ascii_lowercase[i - 25]} for i, ch in enumerate(ascii_lowercase)}


class Solution:
    def resultingString(self, s: str) -> str:
        stack = ['']
        for ch in s:
            if stack[-1] in near[ch]:
                stack.pop()
            else:
                stack.append(ch)
        return ''.join(stack)
```
