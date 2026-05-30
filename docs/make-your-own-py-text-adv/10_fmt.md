# 十、休息一下

信不信由你，到现在为止，你实际上已经知道了本书将涉及的大部分 Python 材料。将会有一些新的东西需要学习，但是这本书的其余部分将会集中在游戏的制作上。在这个过程中，我们将获得一些构建应用程序的最佳实践和指南。首先，我们将把代码重新组织成几个文件。

## 将代码组织到多个文件中

首先，我们将创建`items.py`来存储玩家将与之交互的物品的所有类。现在，我们只有武器，但以后我们会增加更多。

`items.py`

```py
class Weapon:
    def __init__(self):
        raise NotImplementedError("Do not create raw Weapon objects.")

    def __str__(self):
        return self.name


class Rock(Weapon):
    def __init__(self):
        self.name = "Rock"
        self.description = "A fist-sized rock, suitable for bludgeoning."
        self.damage = 5


class Dagger(Weapon):
    def __init__(self):
        self.name = "Dagger"
        self.description = "A small dagger with some rust. " \
                           "Somewhat more dangerous than a rock."
        self.damage = 10


class RustySword(Weapon):
    def __init__(self):
        self.name = "Rusty sword"
        self.description = "This sword is showing its age, " \
                           "but still has some fight in it."
        self.damage = 20
```

接下来，我们将用一个`Player`类创建`player.py`。既然库存是真正和玩家关联的，我们就把它作为对象的一个属性。这也意味着与打印库存相关的方法需要转移到`Player`类中。我们完成重组后会报道`import`。

`player.py`

```py
import items


class Player:
    def __init__(self):
        self.inventory = [items.Rock(),
                          items.Dagger(),
                          'Gold(5)',
                          'Crusty Bread']

    def print_inventory(self):
        print("Inventory:")
        for item in self.inventory:
            print('* ' + str(item))
        best_weapon = self.most_powerful_weapon()
        print("Your best weapon is your {}".format(best_weapon))

    def most_powerful_weapon(self):
        max_damage = 0
        best_weapon = None
        for item in self.inventory:
            try:
                if item.damage > max_damage:
                    best_weapon = item
                    max_damage = item.damage
            except AttributeError:
                pass

        return best_weapon
```

请注意，这些方法与前面的相似，但不完全相同。现在我们在一个对象内部，我们需要在适当的时候使用`self`。

最后，我们需要清理我们的游戏功能来解释这些变化。

`game.py`

```py
from player import Player


def play():
    print("Escape from Cave Terror!")
    player = Player()
    while True:
        action_input = get_player_command()
        if action_input in ['n', 'N']:
            print("Go North!")
        elif action_input in ['s', 'S']:
            print("Go South!")
        elif action_input in ['e', 'E']:
            print("Go East!")
        elif action_input in ['w', 'W']:
            print("Go West!")
        elif action_input in ['i', 'I']:
            player.print_inventory()
        else:
            print("Invalid action!")


def get_player_command():
    return input('Action: ')


play()
```

## 从其他文件导入

因为我们将代码移动到了其他文件(或模块)中，所以我们需要一种方法让代码能够引用那些模块。关键字`import`可以用来从其他模块中获取对象。它出现在 Python 文件的顶部。

有两种主要风格:

```py
import module
```

和

```py
from module import ClassName
```

第一种风格让我们可以访问被引用模块中的所有类。但是，我们必须在该模块中的任何类前面加上模块名。比如在玩家的库存里，我们要写`items.Rock()`，意思是`items`模块里的`Rock`类。如果我们只保留`Rock()`，Python 会搜索`player`模块，自然不会找到这个类。

当您只需要一个模块中的一两个类时，通常使用第二种风格。在我们的游戏中，`player`模块只有一个类，所以我们可以使用任何一种风格。为了可读性，我更喜欢`player = Player()`而不是`player = player.Player()`，所以我选择了第二种`import`样式。

现在运行游戏，并验证游戏是否像以前一样运行。这些变化是重构的一个例子。重构是我们在不影响代码行为的情况下提高代码质量的工作。定期后退一步重构代码总是一个好主意，否则你会发现自己有很多杂乱的代码。在企业界，我们通常称之为“遗留”代码。没人想碰遗留代码。

虽然这里的导入看起来很神奇，但那只是因为所有的模块都在我们运行代码的目录中。Python 在几个不同的位置搜索模块。如果你想了解更多，你可以阅读`PYTHONPATH`。否则，请记住，你不能将模块放到文件系统中的任意位置，然后期望它们被 Python 拾取。

## 家庭作业

这一次，作业是复习:

1.  回顾一下这些章节，回顾一下你曾经纠结过的事情。否则，休息一下，准备一头扎进世界大厦！

Footnotes 1

[`https://docs.python.org/3/using/cmdline.html`](https://docs.python.org/3/using/cmdline.html)