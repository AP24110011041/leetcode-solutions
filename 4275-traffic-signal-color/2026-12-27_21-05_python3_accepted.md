# 4275. Traffic Signal Color
  
<br>**Problem:** https://leetcode.com/problems/traffic-signal-color/<br>

**Difficulty:** Easy<br>
**Topics:** Math, String, Simulation<br>
**Language:** python3<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-27 21:05 local time

**Runtime:** 0 ms (beats 100%)
**Memory:** 19.2 MB (beats 17.4657%)


<!-- leetgit:submissionId=2226030526 codeHash=70bb326171290974e72da27bd0a47e1148e429721ee4caa96d62d9635f5f0fda notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```python3
class Solution:
    def trafficSignal(self, timer: int) -> str:
        if timer == 0:
            return "Green"
        if timer == 30:
            return "Orange"
        if 30 < timer <= 90:
            return "Red"
        return "Invalid"
```
