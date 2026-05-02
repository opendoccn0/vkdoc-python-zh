# 在同一个可迭代对象上创建两个不同的生成器。内存高效。
true_part, false_part = itertools.tee(
(i, predicate(i)) for i in new_iterable)
return (
(i for i, predicate_is_true in true_part if predicate_is_true),
(i for i, predicate_is_true in false_part if not predicate_is_true))
```

在 `partition()` 函数中，`tee()` 函数用于根据谓词函数将可迭代对象拆分为两部分。`true_part` 迭代器将包含谓词函数返回 True 的值，而 `false_part` 迭代器将包含谓词函数返回 False 的值。这是通过使用生成器表达式来过滤 `true_part` 和 `false_part` 迭代器，基于谓词函数的结果来实现的。

## zip_longest

`zip_longest` 用于将多个可迭代对象中的元素组合起来，用指定的填充值填充缺失的值。`zip_longest` 与 `zip` 函数类似，因为它将多个可迭代对象中的元素组合成元组。但它在最长的可迭代对象耗尽后继续进行，用指定的填充值填充较短的迭代对象。

例如，`list(zip_longest('AB', '1234', fillvalue='-'))` 将输出 `[('A', '1'), ('B', '2'), ('-', '3'), ('-', '4')]`。

以下是从 *salt* 中 `itertools.zip_longest` 使用的示例：

```
