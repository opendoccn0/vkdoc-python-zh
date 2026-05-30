# 2) 检查从左侧缩短的文本

```python
for i in range(left + 1, right):
    left_part_is_palindrome = is_palindrome_rec_in_range(input, i, right)
    if left_part_is_palindrome:
        new_candidate = input[i:right + 1]
        results.add(new_candidate)
```