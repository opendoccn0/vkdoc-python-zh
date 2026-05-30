# 按索引设置值

`self.__dict__[key] = value`

`return`

`def buy(self, purchase):`

""" 购买物品

如果物品在商店中且玩家拥有足够的金币，则购买该物品。

接受一个参数 `purchase`，即你想要购买的物品名称。

"""

`items = [item for item in shop.inventory`

`if issubclass(type(item), Thing) and \`

`item.name == purchase.capitalize()]`

`if items == []:`

`print("我们没有", purchase, "出售。") elif 0 < items[0].gold <= self.gold:`

`item = items[0]`

`msg = fix_gender(self.gender, self.name + " 给自己买了些装备")`

`print(msg)`

`print("你花费", item.gold, "枚金币购买了一个", purchase, "。") self.gold -= item.gold`

`self.inventory.append(item)`

`print("你的背包里有", self.strInv(), "。") print("你还剩", self.gold, "枚金币。") else:`

`print("你的金币不够购买该物品。")`

`return purchase`

`def strike(self, target):`

"""计算攻击（或未命中）的速度

接受一个参数：

`target` 是另一个 `Player` 对象

此方法从玩家对象中查找数值

并返回一个加权的半随机整数

代表攻击的速度。

"""

`weapon = self.weapon`

Download at WoweBook.Com

第 9 章 ■ 类

`armour = target.armour`

`attack_chance = roll(99)`

`attack_velocity = self.speed + weapon.speed + attack_chance`

`target_velocity = target.prot + armour.speed + roll(target.brainz) velocity = (attack_velocity - target_velocity)`

`return int(velocity)`

`class Thing(GameObject):`

"""工具与宝藏

接受四个必需参数：

`Thing(name, gold, strength, speed)`

其中 `name` 是字符串，`gold`、`strength`、`speed` 是 0-99 之间的整数。

`Thing` 对象在很大程度上是不可变的，并且没有公开方法。

属性可以使用索引表示法检索。

"""

`def setStrength(self, value):`

`self._strength = value`

`def getStrength(self):`

`return self._strength`

`strength = property(getStrength)`

`def setSpeed(self, value):`

`self._speed = value`

`def getSpeed(self):`

`return self._speed`

`speed = property(getSpeed)`

`def __init__(self, name, gold, strength, speed):`

`self.setGold(gold)`

`self.setStrength(strength)`

`self.setSpeed(speed)`

`self.setName(name)`

`self.setDesc('')`

`def __str__(self):`

`return str(self.name)`

`def __repr__(self):`

`stats = 'Thing({_name!r}, {_gold!s}, {_strength!s} \`

`, {_speed!s})'.format(**vars(self))`

`return stats`

`def __len__(self):`

`return len(vars(self))`

Download at WoweBook.Com

第 9 章 ■ 类

`def __getitem__(self, key):`

`names = vars(self)`

`try:`

`item = names[key]`

`except:`

`item = 0`

`return item`

`class Weapon(Thing):`

"""武器 - `Thing` 的子类"""

`def __repr__(self):`

`stats = 'Weapon({_name!r}, {_gold!s}, {_strength!s} \`

`, {_speed!s})'.format(**vars(self))`

`return stats`

`class Armour(Thing):`

"""护甲 - `Thing` 的子类"""

`def __repr__(self):`

`stats = 'Armour({_name!r}, {_gold!s}, {_strength!s} \`

`, {_speed!s})'.format(**vars(self))`

`return stats`

`class Location(GameObject):`

"""游戏地点

接受两个可选参数，可以是：

`Location([name])` - 创建一个名为 *name* 的新地点。

`Location([dict])` - 从字典加载一个已存储的地点。地点提供了游戏进行的场景。

地点有几个公开方法：

`Location.enter(player)` - 将玩家添加到地点并提供提示。

`Location.interpret(command, player)` - 执行游戏内命令。

`Location.combat()` - 初始化战斗序列。

`Location.resolve_conflict(attacker, target)` - 解决战斗回合。

`Location.exit(player)` - 将玩家从地点移除。

"""

`def __init__(self, name = '某处', store = {}):`

`if store == {}:`

`self._name = name.capitalize()`

`self._desc = "看起来像个建筑工地，没什么可看的。"`

`self.setInv([])`

`self.commands = {'look':'print({0!s})',`

`'attack':'self.combat()',`

`'say':'print(me.name, \`

`"说", {0!r})'}`

`else:`

`self.__dict__ = store`

Download at WoweBook.Com

第 9 章 ■ 类

`def __str__(self):`

`rpcs = [item.name for item in self.inv if issubclass(type(item), \ Player)]`

`stuff = [str(item) for item in self.inv if issubclass(type(item), Thing)]`

`view = """`

`<==|#|==\{_name!s}/==|#|==>`

`{_desc!s}`

`内容物：`

`{0!s}`

`玩家：`

`{1!s}`

`<==|#|==\@@@@/==|#|==>`

`""".format(join_with_and(stuff), join_with_and(rpcs), **vars(self)) return view`

`def __repr__(self):`