# 打印合适的未命中信息

```python
if velocity < vel_min:
    vel_min = velocity

miss_type = int(velocity / vel_max)
if miss_type > 7:
    miss_type = 7

if trace:
    print("\t\t 未命中#", miss_type)
    print(players[attacker]['Name'], \
          fix_gender(players[attacker]['Gender'], misses[miss_type]), \
          players[target]['Name'])
```