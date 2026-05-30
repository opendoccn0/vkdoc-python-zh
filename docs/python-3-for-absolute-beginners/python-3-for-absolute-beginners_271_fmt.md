# 打印胜利者

`trace("胜利者:", players[0])`

`print(players[0].name, "获胜！")`

`trace("""最大伤害 | 速度`

`{0} | {1}`

`{2} | {3}`

`""".format(self._dam_max, self._vel_max, self._dam_min, self._vel_min))` return

def exit(self, player):

"""玩家离开某个地点时运行的命令 接受一个参数 - 一个 Player 对象。

从地点的库存中移除该玩家。

如果该玩家已死亡，则显示“游戏结束”信息。

也不返回任何值。

"""

if player.name in self.inventory:

self.inventory.remove(player.name)

print("你离开了", self.name)

else:

print("游戏结束")

return

class Shop(Location):

"""Location 的子类，允许交易。

与 Location 相同，但 Shop.commands 允许不同的游戏命令。

str() 输出不同，以便显示价格列表。

"""

def __init__(self, name = '某处', store = {}):

super().__init__(name, store)

Download at WoweBook.Com

第 9 章 ■ 类

self.commands = {'look':'print({0!s})',

'buy':'player.buy("{0}")'}

def __str__(self):

stock_list = [" {0!s:10}{1: >3}".format(item, item.gold) for item in self.inventory

if issubclass(type(item),\

Thing)]

view = """

<==|#|==\{_name!s}/==|#|==>

{_desc!s}

库存清单:

{0!s}

<==|#|==\@@@@/==|#|==>

""".format('\n'.join(stock_list), **vars(self)) return view

def trace(*text):

"""用于故障排除的详细输出 接受与 print() 相同的参数

"""

if trace_on:

print(" <<-::", *text)

return

def join_with_and(sequence):

"""用逗号和最后两项之间的 'and' 连接列表 接受一个序列并返回一个句子。

"""