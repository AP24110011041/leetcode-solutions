# 278. First Bad Version
  
<br>**Problem:** https://leetcode.com/problems/first-bad-version/<br>

**Difficulty:** Easy<br>
**Topics:** Binary Search, Interactive<br>
**Language:** python3<br>
**Status:** Accepted<br>
**Submitted:** 2027-01-01 21:16 local time

**Runtime:** 42 ms (beats 89.17420000000001%)
**Memory:** 19.3 MB (beats 5.267699999999989%)


<!-- leetgit:submissionId=2229588777 codeHash=74766c6a9d0d46802fa80ef484cbade04c4db7de16838a1a09f5c82488cf4441 notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```python3
class Solution:
    def firstBadVersion(self, n: int) -> int:
        left, right = 1, n
        first_bad = n
        
        while left <= right:
            mid = (left + right) // 2
            
            if isBadVersion(mid):
                first_bad = mid
                right = mid - 1  # Check left for earlier bad
            else:
                left = mid + 1   # Search right
        
        return first_bad
```
