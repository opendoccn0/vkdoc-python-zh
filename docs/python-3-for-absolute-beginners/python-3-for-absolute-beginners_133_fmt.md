# 使用 ziply 函数创建对战列表

```python
matches = ziply(range(0, len(players)))

if trace:
    print(matches)

for attacker, target in matches:
    life_left = players[target]['life']
```