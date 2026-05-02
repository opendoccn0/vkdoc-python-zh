# trees 必须非空
x = trees
y = trees.sibling
while y is not None:
if y.value < x.value:
x = y
y = y.sibling
return x
def get_min(trees):
return get_smallest(trees).value
```

这个复杂度比左偏堆要差，*O*(log *n*) 对比 *O*(1)，但我们稍后会在 `Heap` 类中缓存最小值，从而获得常数时间的操作。

这次我们没有使用 `merge()` 进行插入，而是使用了 `insert_tree()`，但在删除操作和线性时间构建堆时，我们仍然需要 `merge()` 函数。

我们按如下方式实现 `merge()`：

```
def merge(x, y):

