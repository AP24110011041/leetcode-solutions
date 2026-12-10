# 2388. Replace Elements in an Array
  
<br>**Problem:** https://leetcode.com/problems/replace-elements-in-an-array/<br>

**Difficulty:** Medium<br>
**Topics:** Array, Hash Table, Simulation<br>
**Language:** python3<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-11 00:52 local time

**Runtime:** 44 ms (beats 97.717%)
**Memory:** 57.4 MB (beats 85.84490000000002%)


<!-- leetgit:submissionId=2214241444 codeHash=658f5e309fdeda97e061d9bce83736f838f17f423587d8a6978ee73b5d1cda8d notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```python3
class Solution:
    def arrayChange(self, nums: list[int], operations: list[list[int]]) -> list[int]:
        final = {}
        for old, new in reversed(operations):
            final[old] = final.get(new, new)
        return [final.get(old, old) for old in nums]
```
