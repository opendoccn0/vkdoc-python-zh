# 验证属性

```python
if 0 < life < 100:
    profile['life'] = life
else:
    profile['life'] = roll(33, 3)

if 0 < magic < 100:
    profile['magic'] = magic
else:
    profile['magic'] = roll(33, 3)

if 0 < prot < 100:
    profile['prot'] = prot
else:
    profile['prot'] = roll(33, 3)

profile['gold'] = gold
```