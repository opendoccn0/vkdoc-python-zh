# 递归下降

```python
draw_snowflake(turtle, length // 3, depth - 1)

turtle.back(length)

screen = turtle.Screen()

turtle.speed(10)

draw_snowflake(turtle, 240, 5)

screen.exitonclick()
```

## 第 3 章 递归

### 3.1.3 数字各位数相乘的步骤

为了结束算法示例，我想再次阐明各个步骤和自调用。作为一个人为的例子，使用数字各位数的乘法，也称为叉积，例如对于数值 257 ⇒ 2 ∗ 5 ∗ 7 = 10 ∗ 7 = 70。

使用取模运算，提取各个数字及其乘法可以非常简单地进行如下实现：

```python
def multiply_all_digits(value):
    remainder = value // 10
    digit_value = value % 10
    print("multiply_all_digits: %-10d | remainder: %d, digit: %d" %
          (value, remainder, digit_value))
    if remainder > 0:
        result = multiply_all_digits(remainder)
        print("-> %d * %d = %d" % (digit_value, result, digit_value *
                                    result))
        return digit_value * result
    else:
        print("-> " + str(value))
        return value
```

让我们看看数字 1234 和 257 的输出：

```
>>> multiply_all_digits(1234)
multiply_all_digits: 1234 | remainder: 123, digit: 4
multiply_all_digits: 123 | remainder: 12, digit: 3
multiply_all_digits: 12 | remainder: 1, digit: 2
multiply_all_digits: 1 | remainder: 0, digit: 1
-> 1
-> 2 * 1 = 2
-> 3 * 2 = 6
-> 4 * 6 = 24
```

```
>>> multiply_all_digits(257)
multiply_all_digits: 257 | remainder: 25, digit: 7
multiply_all_digits: 25 | remainder: 2, digit: 5
multiply_all_digits: 2 | remainder: 0, digit: 2
-> 2
-> 5 * 2 = 10
-> 7 * 10 = 70
```

可以清晰地看到递归调用是如何随着数字序列不断缩短而发生的。最后，结果基于最后一个数字以相反方向构建或计算出来。

**Python 快捷方式** 同样，通过调用 `functools` 模块中的 `reduce()` 功能可以更轻松地完成整个过程。不过，这里的重点是熟悉数字各位数相乘的递归描述：

```python
import functools

def multiply_all_digits_shorter(value):
    return functools.reduce(lambda x, y: int(x) * int(y), str(value))
```

### 3.1.4 典型问题：无限调用与 RecursionError

递归通常允许以可理解的方式表达和实现问题。一个值得了解的细节是，自调用会导致它们被临时存储在栈上。对于每个函数调用，一个包含被调用函数及其参数信息的所谓栈帧会被存储在栈上。然而，栈的大小是有限的。因此只能进行有限数量的嵌套函数调用——通常大约 990 次。这在之前的实用提示中已经简要讨论过。

大量的递归调用可能导致 `RecursionError: maximum recursion depth exceeded`（超出最大递归深度）。有时出现这个问题是因为递归中没有终止条件，或者条件表述不正确。