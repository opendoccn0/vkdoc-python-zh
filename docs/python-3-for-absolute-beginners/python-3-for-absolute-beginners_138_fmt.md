# 计算攻击造成的伤害

`damage`, `potential_damage` = `calc_damage(attacker, target, velocity)` if `trace`:

```
print()
print("\t\t 伤害:", damage, potential_damage)
```

if `damage` > `dam_max`:

```
dam_max = damage
```