# 检查玩家是否有护甲

`profile['armour'] = (0,0,50)`

```python
for armour_type in armour_types:
    if armour_type in profile['inventory']:
        profile['armour'] = stock[armour_type]
```

`print(profile['Name'], "现在已准备好战斗。")`