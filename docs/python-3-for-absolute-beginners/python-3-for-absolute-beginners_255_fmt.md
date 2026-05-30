# 可以匹配字符串或 Thing 对象（即 GameObject）

```python
objects = [str(i) for i in self.inv]

if item in self.inv:
    return True
elif item in objects:
    return True
else:
    return False
```

## interpret 方法

```python
def interpret(self, command, player):
    """游戏命令解释器

    接受两个参数：
    command - 命令字符串
    player - 玩家对象

    通过从 self.commands 检索字符串、格式化并将其发送到 exec() 来执行命令字符串。
    它不返回任何值。

    注意：可能有更安全的方法来做到这一点。;-)
    """
    here = self
    me = player
    command_list = command.split()

    if command != '' and command_list[0] in self.commands:
        command = self.commands[command_list[0]]
        if len(command_list) > 1:
            command = command.format(' '.join(command_list[1:]), target=player)
        else:
            command = command.format('self', target=player)

    trace("命令:", command)

    try:
        exec(command)
    except:
        print("做不到。")
    return
```

## enter 方法

```python
def enter(self, player):
    """玩家进入地点时运行的命令

    接受一个玩家对象作为参数。
    将玩家添加到地点的库存中
    提供命令行提示，直到调用 'exit'。
    无返回值。
    """
    command = 'enter'
    self.inventory.append(player.name)
    print(self)
    print("你进入了", self.name)

    while command != 'exit':
        command = input(":-> ")
        self.interpret(command, player)

    self.exit(player)
    return
```

## damage 方法

```python
def damage(self, attacker, target, velocity):
    """计算攻击的伤害

    接受三个参数：
    attacker 和 target 是 Player 对象
    velocity 是一个整数，代表攻击的速度。

    返回一个包含两个整数的元组 - 实际伤害和潜在伤害
    """
    attack_strength = int(attacker.strength)
    weapon_damage = int(attacker['weapon'].strength)
    attack_damage = attack_strength + weapon_damage + int(velocity) - roll(172)

    target_strength = int(target.strength)
    armour_strength = int(target['armour'].strength)
    target_chance = roll(int(target.brainz) * 3)
    target_defence = target_strength + armour_strength + target_chance

    potential_damage = int((attack_damage - target_defence) * 0.3)
    if potential_damage < 1:
        potential_damage = 2

    damage = random.randint(1, potential_damage)
    return int(damage), int(potential_damage)
```

## resolve_conflict 方法

```python
def resolve_conflict(self, attacker, target):
    """冲突解决

    接受两个 Player 对象作为参数，分别代表 *攻击者* 和 *目标*。
    计算速度，命中或未命中，计算并施加适当的伤害。
    向世界输出对行动的评论。
    如果该击打导致死亡则返回 True，如果未命中则返回 False。
    """
    life_left = target.life
```