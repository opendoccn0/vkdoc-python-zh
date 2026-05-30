# 常量

`armour_types = set(['shield','cuirass','armour'])`

`hits = ('hits','bashes','smites','whacks', 'shreds','stabs','mutilates','lunges at','slashes', 'lacerates', 'carves up','wipes the floor using')`

`misses = ('misses', 'nearly hits', 'tickles', 'fumbles', 'fails to connect with', 'swipes wildly at', 'flails ineffectually at', 'gets nowhere near', 'hurts themself badly as a result of gross stupidity', 'nearly decapitates themself instead of', 'hits themself on the foot, to the amusement of')`

`damage_report = ('a small insult', 'a flesh wound', 'a deep gouge', 'ragged tearing of skin', 'blood to spurt everywhere', 'massive head injuries','savage laceration', 'a fractured rib-cage','facial mutilation','the skull to split in two')`

`life_changing = ('a scar.','internal bruising.','serious blood-loss.', 'other debilitating injuries.', 'chronic concussion.', 'leaving a severed limb dangling at a horrible angle.', 'multiple fractures.','a broken neck.', 'the rupturing of internal organs.','a decisive mortal blow.')`

## `GameObject`

```python
class GameObject:
    """通用游戏对象

    一个类统治所有。

    该类设置了所有 `GameObject` 子类可用的属性。它没有自己的方法。其理念是，其他游戏对象（玩家、物品和地点）都是 `GameObject` 的子类；所有 `GameObject` 共享的功能应放在此处。

    文本属性：名称、描述、性别和种族。

    基础属性：力量、智力、速度和魅力。

    衍生属性：生命、魔法、防护和金币。

    外加一个物品清单。

    """

    def setName(self, name):
        self._name = name.title()

    def getName(self):
        return self._name

    name = property(getName, setName)

    def setDesc(self, desc):
        self._desc = desc.capitalize()

    def getDesc(self):
        return self._desc

    desc = property(getDesc, setDesc)

    def setGender(self, gender):
        gender = gender.lower()
        if gender.startswith('f'):
            self._gender = 'female'
        elif gender.startswith('m'):
            self._gender = 'male'
        else:
            self._gender = 'neuter'

    def getGender(self):
        return self._gender

    gender = property(getGender, setGender)

    def setRace(self, race):
        race = race.capitalize()
        if race.startswith('P'):
            self._race = 'Pixie'
        elif race.startswith('V'):
            self._race = 'Vulcan'
        elif race.startswith('G'):
            self._race = 'Gelfling'
        elif race.startswith('T'):
            self._race = 'Troll'
        else:
            self._race = 'Goblin'

    def getRace(self):
        return self._race

    race = property(getRace, setRace)

    def setStrength(self):
        self._strength = roll(33,3)

    def getStrength(self):
        return self._strength

    strength = property(getStrength)

    def setBrainz(self):
        self._brainz = roll(33,3)

    def getBrainz(self):
        return self._brainz

    brainz = property(getBrainz)

    def setSpeed(self):
        self._speed = roll(33,3)

    def getSpeed(self):
        return self._speed

    speed = property(getSpeed)

    def setCharm(self):
        self._charm = roll(33,3)

    def getCharm(self):
        return self._charm

    charm = property(getCharm)

    def setLife(self, value):
        self._life = int(value)

    def getLife(self):
        return self._life

    life = property(getLife, setLife)

    def setMagic(self, value):
        self._magic = int(value)

    def getMagic(self):
        return self._magic

    magic = property(getMagic, setMagic)

    def setProt(self, value):
        self._prot = int(value)

    def getProt(self):
        return self._prot

    prot = property(getProt, setProt)

    def setGold(self, value):
        self._gold = int(value)

    def getGold(self):
        return self._gold

    gold = property(getGold, setGold)

    def setInv(self, contents):
        self.inv = contents

    def getInv(self):
        return self.inv

    def strInv(self):
        flatlist = [str(item) for item in self.inv]
        text = join_with_and(flatlist)
        return text

    inventory = property(getInv, setInv)
```

## `Player`

```python
class Player(GameObject):
    """角色扮演角色

    接受一个可选的字典作为参数。

    该字典必须包含 `repr(Player)` 的输出

    `Player([dict])`，如果未提供字典，`Player` 将自行生成，提示输入名称、描述、性别和种族。

    `Player` 有两个方法：

    `Player.buy(purchase)`

    `Player.strike(target)`

    """

    def __init__(self, store = {}):
        if store == {}:
            print("\n 新角色\n")
```