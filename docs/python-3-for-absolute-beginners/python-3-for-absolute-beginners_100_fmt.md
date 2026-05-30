# 计算打击造成的伤害

`attack_strength = players[attacker]['Muscle']`

`weapon_damage = players[attacker]['weapon'][1]`

`attack_damage = attack_strength + weapon_damage + velocity`

`target_strength = players[target]['Muscle']`

`armour_strength = players[target]['armour'][1]`

`target_chance = random.randint(9,players[target]['Brainz'])`

`target_defence = target_strength + armour_strength + target_chance`

`potential_damage = (attack_damage - target_defence)`

```
if potential_damage < 1:
    potential_damage = 2
```

`damage = random.randint(1,potential_damage)`

```
if trace:
    print()
    print("\t\tDamage:", damage)
    if damage > dam_max:
        dam_max = damage
```