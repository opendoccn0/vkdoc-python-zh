# 计算打击速度

Download at WoweBook.Com

## 第 5 章 ■ 使用列表

```python
attack_speed = players[attacker]['Speed']
weapon_speed = players[attacker]['weapon'][2]
attack_chance = random.randint(1, players[attacker]['Brainz'])
attack_velocity = attack_speed + weapon_speed + attack_chance
target_prot = players[target]['prot']
armour_speed = players[target]['armour'][2]
target_velocity = target_prot + armour_speed
velocity = (attack_velocity - target_velocity) / 2

if trace:
    print("\t", velocity)

if velocity > 0:
    if velocity > vel_max:
        vel_max = velocity
    hit_type = int(7 * velocity / vel_max)
    if hit_type > 7:
        hit_type = 7
    if trace:
        print("\t\tHit#", hit_type)
    print(players[attacker]['Name'], hits[hit_type], \
          players[target]['Name'])
else:
    if velocity < vel_min:
        vel_min = velocity
    miss_type = int(velocity / vel_max)
    if miss_type > 7:
        miss_type = 7
    if trace:
        print("\t\tMiss#", miss_type)
    print(players[attacker]['Name'], misses[miss_type], \
          players[target]['Name'])
    continue
```