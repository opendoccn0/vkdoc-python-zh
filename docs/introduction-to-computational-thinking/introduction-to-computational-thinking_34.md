# t 的秩不能大于 trees 的秩。
if trees is None: return t
if t.rank < trees.rank:
return sib(t, trees)
else:
return insert_tree(link(t, trees), trees.sibling)
```

显然，该函数的时间复杂度与列表大小成线性关系，因此为 *O*(log *n*)。这样，我们就能在对数时间内插入元素。

从注释中可以看出，这个函数要求 `trees` 按递增秩排序，因此你不能直接将其用于树的子节点——不过，无论如何，你也不能在不违反二项树不变量的情况下，向一棵二项树的子节点中添加单棵树。它已经拥有了允许的子节点数量。我们只在拥有已排序树列表时使用 `insert_tree()`，而不会用它向其他树添加子节点。我们只使用 `link()` 来完成后者。

我们也可以在 *O*(log *n*) 时间内获取最小元素。具体做法是遍历二项树列表。所有二项树都满足堆性质，因此每棵树中的最小值都在根节点；所以，所有树中根节点的最小值就是堆中的最小值：

```
def get_smallest(trees):

