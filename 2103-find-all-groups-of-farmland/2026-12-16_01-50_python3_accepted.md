# 2103. Find All Groups of Farmland
  
<br>**Problem:** https://leetcode.com/problems/find-all-groups-of-farmland/<br>

**Difficulty:** Medium<br>
**Topics:** Array, Depth-First Search, Breadth-First Search, Matrix<br>
**Language:** python3<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-16 01:50 local time

**Runtime:** 49 ms (beats 84.54920000000003%)
**Memory:** 33.9 MB (beats 61.37310000000001%)


<!-- leetgit:submissionId=2217958609 codeHash=ab452b3ef6d5868a188581005b565c301efcede390ffef11e05bd4750da4a57c notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```python3
class Solution:
    def findFarmland(self, land: List[List[int]]) -> List[List[int]]:
        rows, cols = len(land), len(land[0])
        ans = []
        for r in range(rows):
            for c in range(cols):
                if land[r][c]:  # the top left corner of a new field
                    r2 = r
                    while r2 < rows and land[r2][c]:
                        c2 = c
                        while c2 < cols and land[r2][c2]:
                            land[r2][c2] = 0
                            c2 += 1
                        r2 += 1
                    ans.append([r, c, r2 - 1, c2 - 1])
        return ans
```
