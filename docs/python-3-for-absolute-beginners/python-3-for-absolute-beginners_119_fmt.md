# 如果物品有库存且玩家拥有足够金币，则购买该物品。

```python
if purchase in stock:
    if stock[purchase][0] <= profile['gold']:
        test_phrase = profile['Name'] + " 给自己买了些装备"
        print(fix_gender(profile['Gender'], test_phrase))
        print("你花费", stock[purchase][0], "金币购买了一件", purchase)
        profile['gold'] -= stock[purchase][0]
        profile['inventory'].append(purchase)
        print("你的背包里有：", join_with_and(profile['inventory']))
        print("你还剩", profile['gold'], "金币。")
    else:
        print("你的金币不够购买此物品。")
elif purchase == 'done' or purchase == "":
    return profile['inventory'] == [] and profile['gold'] > 10
else:
    print("我们没有", purchase, "的库存。")
    return purchase
```

## `calc_velocity(attacker, target)`

计算攻击（或未命中）的速度。

接受两个参数：

`attacker` 和 `target` 是指向玩家列表的整数指针。

此函数从玩家列表中查找数值，并返回一个加权后的半随机整数，代表攻击的速度。

```python
attack_speed = players[attacker]['Speed']
weapon_speed = players[attacker]['weapon'][2]
attack_chance = roll(players[attacker]['Brainz'])
attack_velocity = attack_speed + weapon_speed + attack_chance

target_prot = players[target]['prot']
armour_speed = players[target]['armour'][2]
target_velocity = target_prot + armour_speed

velocity = (attack_velocity - target_velocity) / 2
return velocity
```

## `calc_damage(attacker, target, velocity)`

计算攻击造成的伤害。

接受三个参数：

`attacker` 和 `target` 是指向玩家列表的整数指针。

`velocity` 是一个整数，代表攻击的速度。

返回一个包含两个整数的元组 - 实际伤害和潜在伤害。

```python
attack_strength = players[attacker]['Muscle']
weapon_damage = players[attacker]['weapon'][1]
attack_damage = attack_strength + weapon_damage + velocity

target_strength = players[target]['Muscle']
armour_strength = players[target]['armour'][1]
target_chance = roll(players[target]['Brainz'])
target_defence = target_strength + armour_strength + target_chance

potential_damage = (attack_damage - target_defence)
if potential_damage < 1:
    potential_damage = 2

damage = random.randint(1, potential_damage)
return damage, potential_damage
```