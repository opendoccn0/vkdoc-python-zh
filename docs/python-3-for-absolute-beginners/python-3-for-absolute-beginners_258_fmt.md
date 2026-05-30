# 打印合适的未命中消息

```python
if velocity < self._vel_min:
    self._vel_min = velocity

miss_type = int(size * velocity / self._vel_max)

if miss_type > size:
    miss_type = roll(7)

if miss_type < 0:
    miss_type = roll(7) - 1

strike_msg = ''.join(['@', str(miss_type)])

print(attacker.name, \
      fix_gender(attacker.gender, \
                 misses[miss_type]), \
      target.name)
```