# 验证属性

```python
if life > 0 and life < 100:
    profile['life'] = life
else:
    life = random.randint(9,99)

if magic > 0 and magic < 100:
    profile['magic'] = magic
else:
    magic = random.randint(9,99)

if prot > 0 and prot < 100:
    profile['prot'] = prot
else:
    prot = random.randint(9,99)

if gold > 0:
    profile['gold'] = gold
else:
    gold = random.randint(9,99)
```