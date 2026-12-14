# 2193. Count Fertile Pyramids in a Land
  
<br>**Problem:** https://leetcode.com/problems/count-fertile-pyramids-in-a-land/<br>

**Difficulty:** Hard<br>
**Topics:** Array, Dynamic Programming, Matrix<br>
**Language:** python3<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-14 13:05 local time

**Runtime:** 86 ms (beats 76.80000000000004%)
**Memory:** 35.3 MB (beats 7.200000000000002%)


<!-- leetgit:submissionId=2216683477 codeHash=4fb5a4bb254ed0fd8d22bcd5921ecfbe1250269a93cfb73248daca7e43f131a8 notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```python3
from typing import List
import numpy as np

class Solution:
    def countPyramids(self, grid: list[list[int]]) -> int:
        arr = np.asarray(grid, dtype=np.int32)
        if arr.shape[0] < 2 or arr.shape[1] < 3:
            return 0

        def count_cones(mask: np.ndarray) -> int:
            rows, cols = mask.shape
            # dp[c] tracks the max height of a valid causal cone ending at column c
            dp = mask[0].copy()
            total = 0

            for r in range(1, rows):
                # 3-point spatial stencil: {c-1, c, c+1} from previous row
                left = dp[:-2]
                center = dp[1:-1]
                right = dp[2:]

                interior_min = np.minimum(np.minimum(left, center), right)

                next_dp = np.zeros(cols, dtype=np.int32)
                # Boundary columns (c=0 and c=cols-1) cannot expand symmetrically
                next_dp[0] = mask[r, 0]
                next_dp[-1] = mask[r, -1]
                # Interior columns advance the stencil horizon where mask[r, 1:-1] == 1
                next_dp[1:-1] = mask[r, 1:-1] * (1 + interior_min)

                dp = next_dp
                # A cone of height h >= 2 yields (h - 1) nested pyramids
                total += int(np.sum(np.maximum(dp - 1, 0)))

            return total

        forward_cones = count_cones(arr)
        inverse_cones = count_cones(arr[::-1])
        return forward_cones + inverse_cones        
```
