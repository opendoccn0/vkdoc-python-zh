# 否则，尝试对文本字符串进行算术运算时会报错。

```python
curtain_width = (float(window_width) * 0.75) + 20

print('\t', round(curtain_width, 2))

curtain_length = float(window_height) + 15

print('\t\t', round(curtain_length, 2))
```