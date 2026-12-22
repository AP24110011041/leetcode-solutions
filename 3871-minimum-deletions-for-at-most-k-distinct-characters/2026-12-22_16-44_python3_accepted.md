# 3871. Minimum Deletions for At Most K Distinct Characters
  
<br>**Problem:** https://leetcode.com/problems/minimum-deletions-for-at-most-k-distinct-characters/<br>

**Difficulty:** Easy<br>
**Topics:** Hash Table, String, Greedy, Sorting, Counting<br>
**Language:** python3<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-22 16:44 local time

**Runtime:** 6 ms (beats 6.949899999999994%)
**Memory:** 19.4 MB (beats 17.760700000000003%)


<!-- leetgit:submissionId=2222538121 codeHash=c96aa877978533c659bda940a76d039d8569563df75f840cefbbc1744729df42 notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```python3
class Solution:
    def minDeletion(self, s: str, k: int) -> int:
        f = sorted(Counter(s).values())
        remove = max(0, len(f) - k)
        return sum(f[:remove])
```
