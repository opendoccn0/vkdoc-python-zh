# 简化十六进制转换的处理

```python
def as_hex_digit(n):
    if 0 <= n < 9:
        return str(n)
    if 10 <= n <= 15:
```