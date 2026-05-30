# 将魔法变量存储在 spellbook 中

```python
spellbook[label.strip('__')] = value.strip().strip('"')
```