# 2201. Valid Arrangement of Pairs
  
<br>**Problem:** https://leetcode.com/problems/valid-arrangement-of-pairs/<br>

**Difficulty:** Hard<br>
**Topics:** Array, Depth-First Search, Graph Theory, Eulerian Circuit, Eulerian Path, Semi-Eulerian Graph<br>
**Language:** python3<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-07 02:56 local time

**Runtime:** 320 ms (beats 91.84520000000002%)
**Memory:** 82.2 MB (beats 75.53620000000005%)


<!-- leetgit:submissionId=2211052837 codeHash=a8b1304daf22a02e4886fd7a8dd77b194d508b8cc274c322e9d3d9a366f47493 notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```python3
class Solution:
    def validArrangement(self, pairs: list[list[int]]) -> list[list[int]]:
        adj = {}
        balance = {}
        
        for u, v in pairs:
            if u not in adj:
                adj[u] = []
            adj[u].append(v)
            balance[u] = balance.get(u, 0) + 1
            balance[v] = balance.get(v, 0) - 1
            
        start = pairs[0][0]
        for node, deg in balance.items():
            if deg == 1:
                start = node
                break
                
        result = [None] * len(pairs)
        write_idx = len(pairs) - 1
        st = [start]
        
        prev_node = -1
        has_prev = False
        
        while st:
            curr = st[-1]
            neighbors = adj.get(curr, None)
            if neighbors:
                next_node = neighbors.pop()
                st.append(next_node)
            else:
                st.pop()
                if has_prev:
                    result[write_idx] = [curr, prev_node]
                    write_idx -= 1
                prev_node = curr
                has_prev = True
                
        return result
```
