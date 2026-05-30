# 如果武器不可用，则默认使用拳头。

```python
weapon = weapon.lower()

if weapon in profile['inventory']:
    profile['weapon'] = stock[weapon]
else:
    profile['weapon'] = (0, 20, 50)
```