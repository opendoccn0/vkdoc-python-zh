# 人工占位符

`to_process.enqueue((None, level + 1))`

`to_process.enqueue((None, level + 1))`

`for line in lines:`

`print(line)`

## 验证

你已经取得了不少进展。现在你想看看自己的劳动成果。为此，你使用入门示例中的树。第一棵树很好地展示了基本的工作方式。第二棵树是之前示例树的组合，但分别向左和向右旋转，并在一个值为 `BIG` 的新根节点下合并。

```python
def create_tree_print_example_tree():
    F = BinaryTreeNode("F")
    TreeUtils.insert(F, "D")
    TreeUtils.insert(F, "H")
    TreeUtils.insert(F, "B")
    TreeUtils.insert(F, "A")
    TreeUtils.insert(F, "C")
    TreeUtils.insert(F, "I")
    return F

def create_big_tree():
    d4a = example_trees.create_example_tree()
    d4b = example_trees.create_example_tree()
    BIG = BinaryTreeNode("BIG")
    BIG.left = rotate_right(d4a)
    BIG.right = rotate_left(d4b)
    return BIG
```

第 8 章 二叉树

这些函数会生成以下树：

```
F
|-----------+-----------|
D           H
|-----+     +-----|
B       I   |     |
|--+--|     |     |
A   C       |     |
```

```
BIG
|-----------------------+-----------------------|
b2                      f6
|-----------+-----------| |-----------+-----------|
a1          d4          d4          g7
|-----+-----| |-----+-----|
c3          f6          b2          e5
|--+--| |--+--|
e5      g7          a1          c3
```

如果你想看看真正庞大的树是如何渲染的，请为以下结构调用该函数：

```python
def create_monster_tree():
    mon = BinaryTreeNode("MON")
    mon.left = create_big_tree()
    mon.right = create_big_tree()
    return mon
```

在配套项目中，你会找到这个怪物树的双重组合，我戏称它为金刚。

### 8.4 小结：你学到了什么

本章涵盖了本书中可能最复杂的主题——二叉树。与许多其他语言一样，它们并非标准 Python 的一部分。然而，二叉树适用于优雅地解决众多问题。因此，本章进行了介绍。除了旋转之类的内容，甚至数学计算等，也可以使用二叉树非常巧妙地表示和处理。当然，检查二叉树的完整性以及其图形化输出，也是具有挑战性且值得深思的内容。

在下一章中，你将继续学习搜索和排序，它们与二叉树一样，是计算机科学中的重要主题。

# 第 9 章 搜索与排序

搜索和排序是计算机科学中算法与数据结构领域的两个基础主题。Python 为两者都提供了高效的实现，从而为你减轻了大量工作。然而，理解底层算法有助于为特定用例选择最合适的变体。这里我只简要介绍搜索主题，因为它是内置的，并且除了二分搜索（将在 9.1.1 节介绍）之外，没有太多变体。

在本章中，你将主要致力于一些重要的排序算法，因为在此过程中你将学到一些算法技巧。

## 9.1 搜索简介

在管理数据时，有时需要搜索项目，例如名字为“Carsten”的客户或具有特定订单日期的发票。方便的是，所有容器（如列表、集合和字典）都提供了各种方法或函数，例如那些可以用来搜索元素的方法。

### 9.1.1 使用 `in()`、`index()` 和 `count()` 进行搜索

有时你只需要检查某个数据是否存在于容器中。关键字 `in` 可以帮助你。偶尔你可能还想获取元素的位置。这时你可以使用 `index()`，如果元素不存在，它会触发 `ValueError`：

```python
3 in [1, 2, 3]  # => True
[1, 2, 3].index(2)  # => 1
[1, 2, 3].index(4)  # => ValueError
```

© Michael Inden 2022

M. Inden, *Python 挑战*, [`doi.org/10.1007/978-1-4842-7398-2_9`](https://doi.org/10.1007/978-1-4842-7398-2_9)

第 9 章 搜索与排序

此外，重要的是要记住 `index()` 总是返回第一个匹配项的索引。如果有多个相同的元素，并且需要确定它们所有出现的位置，那么你可以结合使用 `in` 和 `enumerate()`。

如果需要，`count()` 会返回相同元素的数量。

```python
print([1, 2, 3, 2].index(2))  # => 1
print([i for i, val in enumerate([1, 2, 3, 2, 4, 2]) if val == 2])  # => [1, 3, 5]
print([1, 2, 3, 2, 4, 2].count(2))  # => 3
```

对于字典，你可以获取键（`keys()`）、值（`values()`）或它们的组合（`items()`）。对于查询，键还有一种简写形式：

```python
programmers = {"Michael": "Python",
               "Tim": "C++",
               "Karthi": "Java"}
if "Karthi" in programmers.keys():
    print("Karthi is here")
```