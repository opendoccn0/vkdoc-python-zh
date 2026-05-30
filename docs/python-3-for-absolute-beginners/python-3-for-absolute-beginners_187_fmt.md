# 检查魔法变量。

```python
if line.startswith('__'):
    label, value = line.split(' = ')
```