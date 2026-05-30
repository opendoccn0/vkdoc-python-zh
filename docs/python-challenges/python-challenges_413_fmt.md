# 查找最小值

```python
for j in range(i + 1, len(values)):
    if values[j] < values[min_idx]:
        min_idx = j
```