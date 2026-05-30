# 打印合适的命中消息

```python
if velocity > self._vel_max:
    self._vel_max = velocity

hit_type = int(size * velocity / self._vel_max)

if hit_type > size:
    hit_type = size

strike_msg = ''.join(['#', str(hit_type)])

print(attacker.name, hits[hit_type], \
      target.name, end=' ')
else:
    size = len(misses) - 1
```