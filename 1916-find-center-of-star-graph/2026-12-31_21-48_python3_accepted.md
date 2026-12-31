# 1916. Find Center of Star Graph
  
<br>**Problem:** https://leetcode.com/problems/find-center-of-star-graph/<br>

**Difficulty:** Easy<br>
**Topics:** Graph Theory<br>
**Language:** python3<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-31 21:48 local time

**Runtime:** 1 ms (beats 42.5809%)
**Memory:** 43.4 MB (beats 37.67979999999997%)


<!-- leetgit:submissionId=2228991356 codeHash=370cae2bc924176c4fb32221e8087ab0318766078f16bbaf1275813244b36b78 notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```python3
class Solution:
    def findCenter(self, edges: List[List[int]]) -> int:
        return edges[0][0] if edges[0][0] in edges[1] else edges[0][1]
```
