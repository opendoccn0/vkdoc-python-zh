# 创建重复 n_pks 次的占位符字符串
placeholders = ", ".join(itertools.repeat("%s", n_pks))
print(placeholders) # 输出：%s, %s, %s
```

在 SQL 查询中，这将如下所示使用：

```
UPDATE table SET values WHERE pk_column IN (%s, %s, %s)
```

在执行查询时，每个 `%s` 将被替换为实际的主键值。

来自 `itertools` 模块的 `count`、`cycle` 和 `repeat` 是可以用于创建无限迭代器的函数。



## 产品

`product(*iterables, repeat=1)` 函数返回输入可迭代对象的笛卡尔积。它与嵌套循环等价。例如，`product(A, B)` 返回的结果与 `((x,y) for x in A for y in B)` 相同。

以下是从 Apache Airflow 中提取的代码片段，它使用 `product` 来创建文件名变体：

```
