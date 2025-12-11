# Two Sum

### Question
Given an array of integers nums and an integer target, return indices of the two numbers such that they add up to target.

---

### Python Solution

```python
def twoSum(nums, target):
    mp = {}
    for i, n in enumerate(nums):
        diff = target - n
        if diff in mp:
            return [mp[diff], i]
        mp[n] = i
```
