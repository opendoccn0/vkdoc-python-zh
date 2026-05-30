# 只要为偶数，就反复除以 2

```python
while remaining_value % 2 == 0 and remaining_value >= 2:
    remaining_value = remaining_value // 2
    prime_factors.append(2)
```