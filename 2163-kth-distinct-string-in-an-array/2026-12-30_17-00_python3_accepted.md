# 2163. Kth Distinct String in an Array
  
<br>**Problem:** https://leetcode.com/problems/kth-distinct-string-in-an-array/<br>

**Difficulty:** Easy<br>
**Topics:** Array, Hash Table, String, Counting<br>
**Language:** python3<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-30 17:00 local time

**Runtime:** 1 ms (beats 91.1321%)
**Memory:** 19.5 MB (beats 14.528199999999998%)


<!-- leetgit:submissionId=2228116395 codeHash=8524b1eb6e090a4fbe9838984efcd22457b978985e6b5ad3d373155967bd5c1b notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```python3
from collections import Counter

class Solution:
    def kthDistinct(self, arr: list[str], k: int) -> str:
        counts = Counter(arr)
        distincts = [s for s in arr if counts[s] == 1]
        return distincts[k - 1] if len(distincts) >= k else ""         
```
