# 2191. Minimum Number of Food Buckets to Feed the Hamsters
  
<br>**Problem:** https://leetcode.com/problems/minimum-number-of-food-buckets-to-feed-the-hamsters/<br>

**Difficulty:** Medium<br>
**Topics:** String, Dynamic Programming, Greedy<br>
**Language:** python3<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-08 00:14 local time

**Runtime:** 2 ms (beats 90.3508%)
**Memory:** 19.7 MB (beats 94.7368%)


<!-- leetgit:submissionId=2211778110 codeHash=c451361b78b192cc6af93f00ebe83054d0a1b34ae543aa3058b93b9fb1d2f8ae notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```python3
class Solution:
    def minimumBuckets(self, hamsters: str) -> int:
        if 'HHH' in f'H{hamsters}H':
            return -1
        return hamsters.count('H') - hamsters.count('H.H')
```
