# 如果找不到要检查的项目，安全状态无法确定！

```python
except (KeyError, SecurityNotCertain):
    raise SecurityNotCertain("无法检查{0}的安全状态".format(check))
```