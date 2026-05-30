# 将提取的字符添加到所有部分解中

```python
for perm in permutations:
    combinations.add(new_first + perm)
return combinations
```

```python
def is_blank(text):
    return not (text and text.strip())
```

这种实现会导致创建大量字符串和集合作为中间缓冲区。如何改进呢？

## 优化算法

对于短字符串，上述缺点可以忽略不计。然而，随着字符串变长，创建所有临时对象和执行字符串操作的影响会变得更加明显。如何避免这种情况呢？

让我们回顾一下在其他解法中看到过的思路。与其拼接字符串，不如巧妙地将它们作为参数传递。其中一个参数定义剩余字符串，另一个参数定义当前已计算出的前缀。

```python
def calc_permutations_mini_opt(text):
    return __calc_permutations_mini_opt_helper(text, "")

def __calc_permutations_mini_opt_helper(remaining, prefix):
```