# 如果物品有库存且玩家拥有足够的金币，则购买该物品。

```python
if purchase in stock:
    ...
elif purchase == 'done' or purchase == "":
    return profile['inventory'] == [] and profile['gold'] > 10
else:
    print("我们没有", purchase, "的库存。")
    return purchase
```

初步测试通过了，于是我决定立即继续推进。

我也厌倦了在角色库存中明明只有一件武器时，却还要被迫选择武器。首先，我需要获取角色已获得武器的列表。这相对容易解决，因为库存中除了护甲之外的所有物品都可以用作武器，所以我构建了一个列表推导式，用于返回 `profile['inventory']` 中不在 `armour_types` 集合内的成员。我根据列表的长度来设定后续操作的条件。如果结果列表只包含一个条目，则自动选择该物品。如果少于一个，角色默认使用拳头。否则，像之前一样提示用户选择武器。

我想知道是否可以使用相同的列表推导式技术来设置护甲属性。于是我将以下代码

```python
for armour_type in armour_types:
    if armour_type in profile['inventory']:
        profile['armour'] = stock[armour_type]
```

替换为

```python
armour_stats = [stock[item] for item in profile['inventory']
                if item in armour_types]
if armour_stats:
    profile['armour'] = armour_stats[0]
else:
    profile['armour'] = (0,0,50)
```

这段代码运行良好，但我不知道这是否算得上一个显著的改进。它没有解决任何特定问题，但确实减少了一层缩进。包含大量嵌套缩进块的代码段通常是重构的良好候选对象，本次练习的目标之一就是减少代码中的缩进层级。然而，这必须与“如果没坏，就别修”的态度相平衡。如果你专注于做出那些能带来最令人满意结果的改动，并在这些改动满足设计要求后立即继续前进，那么编码过程会变得有趣得多。所以，我再次不会在此部分过多停留。

## 保持代码可读性

我还想改进一些输出信息。我希望库存列表在最后两个条目之间用 *and* 分隔，而不是逗号，并且在报告自身行为时能区分性别。

我首先创建了一个空结构：

```python
def join_with_and(sequence):
    """用逗号连接列表，并在最后两项之间使用 'and'
    """
    print("join_with_and(sequence) 被调用")
    return
```

接着，我在主程序中插入了一个虚拟调用：

```python
handbag = join_with_and(profile['inventory'])
```

有了一个空结构，我可以先测试基本调用是否有效，然后再着手设计新函数。这个函数的设计相当简单：1. 弹出列表的最后一项。2. 用逗号连接列表的其余部分。3. 添加单词 *and*，后跟弹出的项目。

我不想在这里使用 `list.pop()`，原因有二：如果函数接收的是一个列表，该方法会就地修改它，并且我会因为此函数的副作用而丢失最后一个条目。此外，我希望这个函数足够通用，以便我也可以向它传递一个元组，因此我使用了切片表示法：`last_item = sequence[-1]`

```python
sentence = ", ".join(sequence[:-1])
sentence = sentence + " and " + last_item
```

这个解决方案对于包含多个项目的列表运行良好，但它仍然会为单个项目的列表添加 *and*。所以我添加了一个 `if...else` 子句，以便单个项目的列表能够直接通过。

实现性别修正看起来稍微复杂一些。同样，我从一个空函数定义开始：

```python
def fix_gender(gender, phrase):
    """用特定性别的代词替换单词 'them'
    """
    print("fix_gender() 被调用，参数为：", gender, phrase)
    return
```

由于实际短语自然出现的几率相当小，我在 `buy_equipment()` 函数中插入了一个虚拟调用来测试我的新函数：

```python
test_phrase = profile['Name'] + " 为自己购买了一些装备"
print(fix_gender(profile['Gender'], test_phrase))
```

在弄清楚如何调用该函数的细节后，填充实际代码变得非常简单：

```python
if gender == 'female':
    sentence = phrase.replace('themself', 'herself')
elif gender == 'male':
    sentence = phrase.replace('themself', 'himself')
else:
    sentence = phrase.replace('themself', 'itself')
return sentence
```

在确认函数调用按预期工作后，现在是时候放置一个调用来修复未命中处理程序那烦人的输出了，该处理程序位于战斗部分的 `velocity` 计算之后。我只需要将对 `misses[miss_type]` 的引用包装到对新函数的调用中：`fix_gender(players[attacker]['Gender'], misses[miss_type])`

测试这个函数的最佳方法是选择一个弱武器，比如为两个战斗者都选择棍棒，以增加未命中的几率。结果令人满意。如果将来需要，扩展替换范围是很容易的，但在这个阶段花更多时间在上面不会带来任何收益。

## 重构矩阵

我想解决的最后一个问题是如何实现两个以上的战斗者。我希望能够创建一个比赛列表，并在战斗部分对其进行迭代。在进行重大的功能更改之前，我做了几个抽象，希望能提高可读性和未来开发的便利性。

同样，我从几个空声明开始。

```python
def calc_velocity(attacker, target):
    """计算命中（或未命中）的速度
    """
    return velocity

def calc_damage(attacker, target, velocity):
    """计算命中的伤害
    """
    return damage
```

接下来，我将代码移入函数中，用对函数的调用替换每个空声明，并逐一测试它们。一旦程序再次无错误运行，我就继续处理添加更多战斗者的最终修改。

对于这个稍微复杂一点的更改，我的想法是将玩家列表与其自身相乘，以生成一个攻击者和目标匹配的矩阵，其中攻击者和目标不是同一个角色。

我首先创建了一个通用函数，用于从几乎任何序列中创建匹配元组。

请注意，我使用了空切片表示法来将给定的序列复制给 `opponents`，这是为了防止在向函数传递全局列表时意外修改它的副作用。

```python
def ziply(sides=None):
    opponents = list(sides[:])
    opponents.reverse()
    matches = [(actor, target) for actor in sides
               for target in opponents
               if target != actor]
    return tuple(matches)
```

同样，主要工作是通过列表推导式完成的，我让函数以不可变形式返回数据，只是为了确保数据不会被任何其他进程意外修改。

接下来是我的新函数的实现。我可以将这段混乱的旧代码

```python
for attacker, player in enumerate(players):
    target = int(not bool(attacker))
```

替换为

```python
matches = ziply(range(0, len(players)))
for attacker, target in matches:
```

这会从 `ziply()` 函数中检索一个列表索引矩阵，然后在每一轮战斗中进行迭代。一旦这个更改在双战斗者设置下测试通过，那么，也只有到那时，才该看看如果我增加 `max_players` 计数会发生什么。理论上，我现在需要做的就这些了。我不应该再去搜索代码来替换随机变量，因为我明智地将这个声明清晰地放在了代码页面开头的偏好设置部分。当然，事情可能没那么简单。我已经注意到有一行代码显然只期望两个玩家。我将值增加到三，并继续进行测试。

新方法出奇地好用，但正如我所料，冲突解决存在一个问题。战斗在第一个角色死亡时结束，该角色的攻击者被宣布为胜利者。我现在需要重写代码，以便战斗持续到只剩下一个玩家站立为止。

实现这一目标最合乎逻辑且最稳健的方法似乎是使用 `del players[target]` 从玩家列表中移除死亡角色，并使用 `while len(players) > 1:` 使 while 循环依赖于该列表包含多个条目。这要干净得多。

这个程序无论如何都不是完美的，但为了完成这个开发阶段，我要做的只是在最开始添加一个提示，用于设置玩家数量。程序满足设计要求，运行干净，没有错误，所以我将发布 0.2 版本。

在将 0.2 版本发布到外界之前，必须处理一些管理事务。

自上一个版本以来，已经做了相当多的更改，所以我需要检查所有的文档字符串和注释，确保它们反映了当前的状态。我还可以创建一个`CHANGELOG`文件，其中包含对更改的简要说明、更改适用的版本号以及更改的日期（一个**日期戳**）。一旦编程项目开始生成额外的文件，将它们全部放在一个以程序命名的单独目录中可能是明智的，或者你可能会发现将所有项目分组到主文件夹中的一个公共`Projects`目录中很有用。

`rpcombat-0.2.py`的完整代码现在如清单6-4所示。

**清单6-4.** 重构后的`rpcombat.py`

```python
#! /usr/bin/env python

"""

rpcombat.py

目的：简单的角色扮演战斗游戏。

目标系统：GNU/Linux

界面：命令行

功能需求：用户必须能够生成多个角色档案，为这些角色装备合适的武器，并模拟角色之间的徒手战斗。

测试方法：跟踪表和游戏测试。

测试值：(Ez, Tall, Pixie, female), (Inkon, Small, Troll, male) 预期结果：所有统计数据应为 (1-99) 范围内的整数。

除此之外，此脚本需要进行游戏测试。

限制：多到数不胜数。

"""

__version__ = 0.2

__maintainer__ = "maintainer@website.com"

__status__ = "原型"
```