# 所有节点测试成功

`return` True

## 验证

你从示例中构建树，并调用刚刚创建的函数。此外，你通过移除 H 节点下的叶子节点来修改树，并再次检查。

```python
def main():
    F = create_completness_example_tree()
    TreeUtils.nice_print(F)
    print("levelorder_is_complete?", levelorder_is_complete(F))
```