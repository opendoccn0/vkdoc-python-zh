# left >= right 或 values[left] != values[right]

返回`left >= right`

返回值由注释隐含的条件决定，如果`left >= right`成立，则`values`不是回文。然而，使用这种变体时，你必须更多地思考返回值。我再次强调，相比于简洁性或性能，我更看重可理解性和可维护性。

## 第 3 章 递归

**Python 快捷方式** 当然，通过调用内置功能`[::-1]`可以更轻松地实现整个过程。这会生成一个字母或元素顺序相反的字符串、列表（甚至数组）。我将在后面的第 4 章和第 5 章中讨论 Python 的这个称为切片的功能。让我们回到检查列表回文属性的练习，使用切片可以极其简洁地编写：

```python
def is_palindrome_shorter(values):
    return values == values[::-1]
```

另外，对于这种变体，请考虑到在数据量巨大的罕见情况下，这里会生成原始列表的一个逆序副本。因此，所需内存是原来的两倍。

### 示例 2：分形生成

如开头所述，递归也可以用于创建图形。下面展示一个图形上简单的变体，它基于尺子的细分：

```
-
==
-
===
-
==
-
```

这可以通过如下两次递归下降来实现：

```python
def fractal_generator(n):
    if n < 1:
        return
    if n == 1:
        print("-")
    else:
        fractal_generator(n - 1)
        print("=" * n)
        fractal_generator(n - 1)
```

![图片 13](img/index-107_1.jpg)

## 第 3 章 递归

如果你使用更复杂的绘图函数而不是 ASCII 字符，你可以利用递归创建令人兴奋且吸引人的形状，例如图 3-3 中的雪花。

**图 3-3.** 使用`draw_snowflake()`的递归图形

这种风格化的雪花表示可以如下实现：

```python
import turtle

def draw_snowflake(turtle, length, depth):
```