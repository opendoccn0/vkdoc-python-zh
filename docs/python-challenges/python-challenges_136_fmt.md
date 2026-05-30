# 此序列结束，开始新序列

```python
if len(current_subsequence) >= len(longest_subsequence):
    longest_subsequence = current_subsequence
    current_subsequence = []
    last_value = current_value
    current_subsequence.append(current_value)
```