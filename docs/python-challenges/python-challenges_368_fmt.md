# 递归终止条件

```python
if not values:  # PEP 8 不推荐使用 len(values) == 0
    return None
```

`mid_idx` = `len(values)` // 2

`mid_value` = `values[mid_idx]`

`new_node` = `BinaryTreeNode(mid_value)`

## 第 8 章 二叉树