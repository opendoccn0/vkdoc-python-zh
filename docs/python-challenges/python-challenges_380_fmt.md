# 递归下降两个子树

**返回** `check_if_nodes_are_symmetric(left.right, right.left)` **和** `check_if_nodes_are_symmetric(left.left, right.right)`

## 进阶算法：值对称

事实上，如果你正确完成了之前的练习，扩展到值检查是很简单的。只需在签名中添加一个布尔参数 `check_value`，并在递归下降之前于适当位置对其进行求值：

```python
def check_if_nodes_and_values_are_symmetric(left, right, check_value):
    if left is None and right is None:
        return True
    if left is None or right is None:
        return False
```