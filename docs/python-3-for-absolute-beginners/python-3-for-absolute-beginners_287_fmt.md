# 遍历存储的错误并打印其类层次结构

```python
for exception_object in store:
    ec = exception_object.__class__
    print(ec.__name__)
    indent = " +-"
    while ec.__bases__:
```