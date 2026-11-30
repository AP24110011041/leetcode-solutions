# 2198. Process Restricted Friend Requests
  
<br>**Problem:** https://leetcode.com/problems/process-restricted-friend-requests/<br>

**Difficulty:** Hard<br>
**Topics:** Union-Find, Graph Theory<br>
**Language:** python3<br>
**Status:** Accepted<br>
**Submitted:** 2026-11-30 11:51 local time

**Runtime:** 12 ms (beats 99.6416%)
**Memory:** 19.8 MB (beats 67.74199999999999%)


<!-- leetgit:submissionId=2206245899 codeHash=0a8db30f0e26ccc0e2af9f36cc6d5d9a8c1a87155d0572b597be591fc494b6f9 notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```python3
class Solution:
    def friendRequests(self, n: int, restrictions: list[list[int]], requests: list[list[int]]) -> list[bool]:
        parent = list(range(n))

        def find(i):
            while parent[i] != i:
                parent[i] = i = parent[parent[i]]
            return i

        friends = [1 << i for i in range(n)]  # friends[b]: the group of leader b, bit i is person i
        banned = [0] * n  # banned[b]: everyone that group cannot take in
        for x, y in restrictions:
            banned[x] |= 1 << y
            banned[y] |= 1 << x

        result = []
        for u, v in requests:
            u, v = find(u), find(v)
            ok = not friends[u] & banned[v]  # nobody in one group is banned for the other
            if ok:
                parent[v] = u  # the two groups join
                friends[u] |= friends[v]
                banned[u] |= banned[v]
            result.append(ok)
        return result
```
