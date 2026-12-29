# 3826. Maximum Profit from Valid Topological Order in DAG
  
<br>**Problem:** https://leetcode.com/problems/maximum-profit-from-valid-topological-order-in-dag/<br>

**Difficulty:** Hard<br>
**Topics:** Array, Dynamic Programming, Bit Manipulation, Graph Theory, Topological Sort, Bitmask<br>
**Language:** python3<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-29 22:21 local time

**Runtime:** 6851 ms (beats 17.051000000000016%)
**Memory:** 185.8 MB (beats 14.747100000000003%)


<!-- leetgit:submissionId=2227579693 codeHash=64b992b93753c976e64efc76435c708f79b9c964d1e9b5ac23aaed5e2c818834 notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```python3
class Solution:
    def maxProfit(
        self, n: int, edges: List[List[int]], score: List[int]
    ) -> int:
        pre = [0] * n
        for u, v in edges:
            pre[v] |= 1 << u

        nodes = [(1 << v, pre[v], score[v]) for v in range(n)]
        f = [-1] * (1 << n)
        f[0] = 0
        for s, profit in enumerate(f):
            if profit == -1:
                continue
            pos = s.bit_count() + 1
            for bit, need, val in nodes:
                if s & bit or s & need != need:
                    continue
                t = s | bit
                candidate = profit + pos * val
                if candidate > f[t]:
                    f[t] = candidate
        return f[-1]
```
