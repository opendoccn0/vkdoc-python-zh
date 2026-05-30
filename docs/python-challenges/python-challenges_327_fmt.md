# 3) 检查从右侧缩短的文本

```python
for i in range(right - 1, left, -1):
    right_part_is_palindrome = is_palindrome_rec_in_range(input, left, i)
    if right_part_is_palindrome:
        new_candidate = input[left:i + 1]
        results.add(new_candidate)
```