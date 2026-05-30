# 递归终止

```python
if len(values) <= 1:
    return True

left = 0
right = len(values) - 1

if values[left] == values[right]:
```