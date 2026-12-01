# 1307. Ugly Number III
  
<br>**Problem:** https://leetcode.com/problems/ugly-number-iii/<br>

**Difficulty:** Medium<br>
**Topics:** Math, Binary Search, Combinatorics, Number Theory, Least Common Multiple, Euclidean Algorithm, Greatest Common Divisor, Inclusion-Exclusion Principle<br>
**Language:** python3<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-01 10:53 local time

**Runtime:** 0 ms (beats 100%)
**Memory:** 19.3 MB (beats 70.10300000000001%)


<!-- leetgit:submissionId=2206910258 codeHash=004f789b86b8d19a013e6c77e0442ecd7da932a969227f501532a449f4146076 notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```python3
class Solution:
    def nthUglyNumber(self, n: int, a: int, b: int, c: int) -> int:
        def fit(cand):
            count = (cand // a) + (cand // b) + (cand // c) \
                    - (cand // ab) - (cand // ac) - (cand // bc) \
                    + (cand // abc)
            return count >= n

        ab = a * b // math.gcd(a, b)
        ac = a * c // math.gcd(a, c)
        bc = b * c // math.gcd(b, c)
        abc = a * bc // math.gcd(a,bc)
        left, right = 1, n * min(a, b, c)
        while left < right:
            mid = left + (right - left) // 2
            if fit(mid):
                right = mid
            else:
                left = mid + 1

        return left
        
```
