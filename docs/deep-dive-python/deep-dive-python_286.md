# 文件：google-research/summae/model.py
def create_perm_label_table(num_s_per_p):
    """创建排列-标签查找表。
    例如，如果 num_s_per_p 是 3，将创建一个键为所有可能排列的字符串的表：{'012', '021', '102', '120', '201', '210'}，值是每个排列的唯一 ID：{0, 1, 2, 3, 4, 5}。
    Args:
        num_s_per_p: 每段句子数，应为 int
    Returns:
        一个查找表，给定一个排列返回一个唯一的类 ID。
    """
    assert isinstance(num_s_per_p, int), type(num_s_per_p)
    perms = list(itertools.permutations(list(range(num_s_per_p))))
    # 例如，当 num_s_per_p = 3 时，perms 如下所示：
    # [(0, 1, 2), (0, 2, 1), (1, 0, 2), (1, 2, 0), (2, 0, 1), (2, 1, 0)].
    perms_as_str = []
    for perm in perms:
        perms_as_str.append("".join(str(n) for n in perm))
    # perms_as_str = ['012', '021', '102', '120', '201', '210'].
    num_s_per_p_factorial = math.factorial(num_s_per_p)  # 6
    # 此表将每个 perms_as_str 中的字符串映射到 0 ~ 5 的唯一 ID。
    return tf.lookup.StaticHashTable(
        tf.lookup.KeyValueTensorInitializer(
            tf.convert_to_tensor(perms_as_str), tf.range(num_s_per_p_factorial)
        ),
        -1,
    )
```

在此代码中，`itertools.permutations` 函数用于生成从 0 到 `num_s_per_p - 1` 的整数列表的所有可能的排列。这里，它如下所示使用：

```
perms = list(itertools.permutations(list(range(num_s_per_p)))):
```

这一行生成了从 0 到 `num_s_per_p - 1` 的整数列表的所有可能的排列。例如，如果 `num_s_per_p` 是 3，它生成列表 `[(0, 1, 2), (0, 2, 1), (1, 0, 2), (1, 2, 0), (2, 0, 1), (2, 1, 0)]`。使用 `list()` 创建所有排列的完整列表可能会快速耗尽内存，特别是对于大型输入大小，因此更安全地以懒惰方式迭代生成器。

## 组合

`combinations(iterable, r)` 函数返回输入可迭代对象中元素的 `r` 长度子序列。组合按字典序顺序输出。因此，如果输入可迭代对象已排序，则组合元组将按排序顺序生成。

以下是从 *salt* 中提取的代码片段，它展示了 `combinations` 的用法：

```
