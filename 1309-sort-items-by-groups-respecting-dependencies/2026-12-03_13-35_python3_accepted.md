# 1309. Sort Items by Groups Respecting Dependencies
  
<br>**Problem:** https://leetcode.com/problems/sort-items-by-groups-respecting-dependencies/<br>

**Difficulty:** Hard<br>
**Topics:** Depth-First Search, Breadth-First Search, Graph Theory, Topological Sort, Directed Acyclic Graph<br>
**Language:** python3<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-03 13:35 local time

**Runtime:** 96 ms (beats 29.05610000000004%)
**Memory:** 43.7 MB (beats 24.149700000000095%)


<!-- leetgit:submissionId=2208480031 codeHash=f0d777cac3fafa4cf86bff211ca20b89037fcd75a00510164bbd97eec78a66d8 notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```python3
class Solution:
    def sortItems(self, n: int, m: int, group: list[int], beforeItems: list[list[int]]) -> list[int]:
        def toposort(before):  # before[v]: everything that must come before v
            after = [[] for _ in before]  # after[u]: everything that waits for u
            for v, earlier in enumerate(before):
                for u in earlier:
                    after[u].append(v)
            need = list(map(len, before))  # need[v]: how many v still waits for
            ready = [v for v, count in enumerate(need) if not count]
            for u in ready:  # the list grows while we walk it
                for v in after[u]:
                    need[v] -= 1
                    if not need[v]:
                        ready.append(v)
            return ready if len(ready) == len(before) else []  # a cycle leaves somebody waiting

        group = [g if g >= 0 else m + i for i, g in enumerate(group)]  # an item without a group is its own group
        before_groups = [[] for _ in range(m + n)]  # the groups that must come before each group
        for i, g in enumerate(group):
            before_groups[g] += [group[j] for j in beforeItems[i] if group[j] != g]

        items, groups = toposort(beforeItems), toposort(before_groups)
        rank = {g: r for r, g in enumerate(groups)}
        return sorted(items, key=lambda i: rank[group[i]]) if items and groups else []
```
