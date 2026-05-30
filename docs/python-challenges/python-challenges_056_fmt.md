# 递归下降

`return` gcd(b, a % b)

**Python 快捷方式** 当然，通过调用 `math` 模块中的内置函数 `gcd()`，可以更直接地完成此任务。

然而，这个任务的目的在于了解 GCD 的递归计算。

```python
>>> import math

>>> math.gcd(42, 7)

>>> math.gcd(42, 14)
```

**解决方案 3b：迭代版最大公约数（★★✩✩✩）**

创建一个用于 GCD 计算的迭代版本。

**算法** 将自我调用转换为一个循环，该循环一直执行，直到满足递归终止的条件。诀窍在于按照递归定义的规定重新赋值变量。

第 3 章 递归

```python
def gcd_iterative(a, b):

    while b != 0:

        remainder = a % b

        a = b

        b = remainder
```