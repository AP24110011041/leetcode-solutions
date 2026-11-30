# 1459. Apply Discount Every n Orders
  
<br>**Problem:** https://leetcode.com/problems/apply-discount-every-n-orders/<br>

**Difficulty:** Medium<br>
**Topics:** Array, Hash Table, Design<br>
**Language:** python3<br>
**Status:** Accepted<br>
**Submitted:** 2026-11-30 11:50 local time

**Runtime:** 179 ms (beats 6.249799999999993%)
**Memory:** 30.8 MB (beats 53.75%)


<!-- leetgit:submissionId=2206245202 codeHash=f9ceee91ddf9d8691f6f169f17645af1b7f723c12848f071c14400b5634803af notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```python3
class Cashier:
    def __init__(self, n: int, discount: int, products: List[int], prices: List[int]):
        self.n = n
        self.discount = discount
        self.products = products
        self.prices = prices
        self.customers = 0

    def getBill(self, product: List[int], amount: List[int]) -> float:
        self.customers += 1
        bill = 0

        for i in range(len(product)):
            j = self.products.index(product[i])
            bill += self.prices[j] * amount[i]

        if self.customers % self.n == 0:
            return bill * (100 - self.discount) / 100
        return float(bill)
```
