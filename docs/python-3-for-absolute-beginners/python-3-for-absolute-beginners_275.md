# 设置地点

arena = Location('主竞技场')

arena.desc = """欢迎来到云谷国，

这里是所有行动发生的地方。你可以输入

*环顾四周* 来查看周围环境；

*说话* 来表达想法，或者直接输入

*攻击* 来参与战斗，

*退出* 来结束游戏。

"""

arena.inventory = []

shop = Shop('商场')

shop.desc = """欢迎光临您友好的本地装备商店！

你可以输入 *购买* 来选购商品，或者输入

*查看* 来浏览库存清单，

*查看我* 来检查你的状态，

*退出* 来结束购物。

"""

shop.inventory = [Armour('盾牌',15,25,50),

Weapon('剑',60,60,50),

Weapon('匕首',25,40,60),

Weapon('长戟',80,75,40),

Weapon('棍棒',15,40,40),

Weapon('连枷',50,60,55),

Download at WoweBook.Com

CHAPTER 9 ■ CLASSES

Weapon('锤子',99,100,40),

Armour('胸甲',30,50,20),

Armour('铠甲',101,100,0),

Thing('灯笼',10,5,30),

Thing('杆子',10,5,50),

Thing('绳索',10,5,70),

Thing('箱子',5,1,90)]

