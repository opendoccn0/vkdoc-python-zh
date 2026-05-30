# 打印合适的命中信息

```python
if velocity > vel_max:
    vel_max = velocity

hit_type = int(7 * velocity / vel_max)

if hit_type > 7:
    hit_type = 7

if trace:
    print("\t\t 命中#", hit_type)
    print(players[attacker]['Name'], hits[hit_type], \
          players[target]['Name'], end="")
else:
```