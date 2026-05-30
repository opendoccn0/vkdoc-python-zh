# 递归下降

`left_part = values[0: mid_idx]`

`right_part = values[mid_idx + 1:len(values)]`

`new_node.left = reconstruct(left_part)`

`new_node.right = reconstruct(right_part)`

`return new_node`

你可以省略函数中间对长度为 1 的判断，而不会改变功能。那么函数将简单地针对空列表被调用两次，并直接终止。对我来说，这种特殊处理更容易理解，但这属于个人品味问题。

## 验证

让我们看看实际实现，并提供任意但适当排序的 `int` 值列表。用此列表调用你的函数，该函数将返回树的根节点作为结果。最后，通过向控制台打印各种信息来验证树是否确实被正确重构。

```python
def main():
    inputs = [[1, 2, 3, 4, 5, 6, 7],
              [1, 2, 3, 4, 5, 6, 7, 8]]
    for values in inputs:
        root = reconstruct(values)
        print_info(root)
```

输出函数的实现很简单：

```python
def print_info(root):
    TreeUtils.nice_print(root)
    print("根节点: ", root)
    print("左子节点: ", root.left)
    print("右子节点:", root.right)
    print()
```

以下简化的输出显示两棵树都被正确重构：

```
|-----+-----|
      2     6
   |--+--| |--+--|
   1  3  5  7
根节点: BinaryTreeNode [item=4, left=BinaryTreeNode [item=2, ..
左子节点: BinaryTreeNode [item=2, left=BinaryTreeNode [item=1, ...
右子节点: BinaryTreeNode [item=6, left=BinaryTreeNode [item=5, ...

|-----------+-----------|
           3           7
   |-----+-----| |-----+-----|
   2     4     6     8
   |--
根节点: BinaryTreeNode [item=5, left=BinaryTreeNode [item=3, ...
左子节点: BinaryTreeNode [item=3, left=BinaryTreeNode [item=2, ...
右子节点: BinaryTreeNode [item=7, left=BinaryTreeNode [item=6, ...
```

### 使用单元测试进行验证

再次使用层序遍历进行单元测试以验证重构：

```python
def test_reconstruct_from_list():
    inputs = [1, 2, 3, 4, 5, 6, 7]
    result_root = reconstruct(inputs)
    result = convert_to_list(result_root)
    assert result == [4, 2, 6, 1, 3, 5, 7]
```

## 解法 8b：从中序/前序遍历重构（★★★✩✩）

假设前序遍历和中序遍历的值序列已给出，每个都准备成一个列表。应使用这些关于任意二叉树的信息来重构相应的树。编写函数 `reconstruct(preorder_values, inorder_values)`。

### 示例

下面给出了两个遍历的值序列。基于这些值，你应该重构出练习前一部分所示的树。

`preorder_values = [4, 2, 1, 3, 6, 5, 7]`

`inorder_values = [1, 2, 3, 4, 5, 6, 7]`

### 算法

为了更好地理解需要两个输入以及算法的原因，让我们再次以根节点的值加粗显示为例，查看前序遍历和中序遍历的值：

前序遍历 **4** 2 1 3 6 5 7

中序遍历 1 2 3 **4** 5 6 7

前序遍历总是以根节点开始，因此你可以根据第一个值首先创建根节点。通过在中序遍历的值序列中搜索根节点的值，你可以确定值如何划分到左子树和右子树。

在中序遍历中，根节点值左边的所有值代表左子树的值。类似地，其右边的值代表右子树的值。

这产生了以下子列表：

左子树: 1 2 3

右子树: 5 6 7

为了递归调用你的函数，你需要找到前序遍历中对应的值序列。如何做到这一点呢？

让我们详细查看前序遍历和中序遍历的值。仔细观察，你可以看到以下模式：

*根节点*

*左子树*

*右子树*

*前序遍历* 4 213 657

*中序遍历* 123 4 567

*左子树*

*根节点*

*右子树*

有了这些知识，你可以按如下方式实现算法，利用切片从原始序列生成适当的块，并用于递归下降：

```python
def reconstruct_clearer(preorder_values, inorder_values):
```