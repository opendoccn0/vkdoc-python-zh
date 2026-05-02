# 生成器推导式
squares_gen = (x**2 for x in range(10))
```

`squares_list` 立即创建并存储所有平方值在内存中，而 `squares_gen` 创建一个生成器对象，它将按需生成平方值。

生成器推导式在以下场景中很有用：

1.  我们正在处理大型数据集，并希望节省内存。

2.  我们只需要迭代序列一次。

3.  我们将结果传递给一个将迭代它的函数。

我们应该记住，生成器在迭代后会被耗尽：

```
squares_gen = (x**2 for x in range(3))
for sqr in squares_gen:
print(sqr)
