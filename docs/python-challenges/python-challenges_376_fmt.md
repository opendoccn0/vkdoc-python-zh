# 前序遍历的左右部分

`left_preorder = preorder_values[1: 1 + index]`

`right_preorder = preorder_values[index + 1: len(preorder_values)]`

`root.left = reconstruct_clearer(left_preorder, left_inorder)`

`root.right = reconstruct_clearer(right_preorder, right_inorder)`

`return root`

## 验证

为了理解重建过程，你需要以三个嵌套列表的形式提供合适的值序列。像往常一样，Pytest 会自动从每个输入中提取前序和中序值。结果以层序遍历的形式给出。这基于图形化表示提供了良好的可追溯性。

第 8 章 二叉树

```python
@pytest.mark.parametrize("preorder_values, inorder_values, expected",
                         [([4, 2, 1, 3, 6, 5, 7], [1, 2, 3, 4, 5, 6, 7],
                           [4, 2, 6, 1, 3, 5, 7]),
                          ([5, 4, 2, 1, 3, 7, 6, 8], [1, 2, 3, 4, 5, 6, 7, 8],
                           [5, 4, 7, 2, 6, 8, 1, 3])])
def test_reconstruct_from_pre_in_order(preorder_values, inorder_values, expected):
    result_root = reconstruct_clearer(preorder_values, inorder_values)
    result = convert_to_list(result_root)
    assert result == expected
```

## 提示：关于重建需要了解的知识

有趣的是，使用所示的算法，任何二叉树都可以被重建，无论它是否也是一棵二叉搜索树（二叉搜索树的节点遵循某种顺序）。但更令人称奇的是，如果前序遍历的值来自一棵二叉搜索树，那么仅基于此就可以重建它，如下所示：

```python
def reconstruct_from_preorder_bst(preorder_values):
```