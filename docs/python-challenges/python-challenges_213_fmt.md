# 第 6 章 数组

**算法** 支持图案需要改变什么？首先，必须将所需的图案传递给函数。有趣的是，填充算法几乎保持不变，仅需修改填充字符的确定方式。这里不再使用固定值，而是调用辅助函数 `find_fill_char()`，该函数确定与位置相关的填充字符。通过使用枚举来表示方向，可以优雅地表达递归下降，替代之前展示的四个单独调用。

```python
def flood_fill_with_pattern(values2dim, x, y, pattern):
    max_y, max_x = get_dimension(values2dim)
```