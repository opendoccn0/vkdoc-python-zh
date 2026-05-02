# 使用两个可迭代对象进行 map
result = map(multiply, list1, list2)
print(list(result))  # 输出：[10, 40, 90, 160]
```

map 操作的结果产生一个迭代器，依次产生 1*10（list1 和 list2 的第一个成员）作为第一个成员，然后是 2*20，3*30，等等。

### filter

`filter` 的签名如下：

*   filter(*function*, *iterable*)

与 `map` 类似，`filter` 接受一个函数和一个可迭代对象作为其参数。它从可迭代对象中构造一个迭代器，对于函数返回 `True` 的元素。它用于从可迭代对象中过滤元素。

在以下来自 `Pyspider` 库的代码中，`filter()` 函数用于从 `map()` 函数的结果中过滤掉 `None` 值：

```
