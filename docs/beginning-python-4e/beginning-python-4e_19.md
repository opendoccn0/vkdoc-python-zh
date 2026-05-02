# fortune.py
import fileinput, random
fruits = list(fileinput.input())
print(random.choice(fruits))
```

现在尝试运行程序，将包含水果列表的文件的名称作为参数传递。对于每次执行，都会完全随机地选择一个水果。

```
$ python fortune.py fruits
strawberry
```

作为最后一个示例，假设你想要你的程序在按下键盘上的 Enter 键时一次发一张牌，并且确保你不会得到同一张牌多次。首先，你制作一副“牌”——一个字符串列表。

```
>>> values = list(range(1, 11)) + 'Jack Queen King'.split()
>>> suits = 'diamonds clubs hearts spades'.split()
>>> deck = ['{} of {}'.format(v, s) for v in values for s in suits]
```

我们刚刚创建的牌堆并不适合玩牌游戏。让我们只看看一些牌：

```
>>> from pprint import pprint
>>> pprint(deck[:12])
['1 of diamonds',
'1 of clubs',
'1 of hearts',
'1 of spades',
'2 of diamonds',
'2 of clubs',
'2 of hearts',
'2 of spades',
'3 of diamonds',
'3 of clubs',
'3 of hearts',
'3 of spades']
```

有点太有序了，对吧？这很容易解决。

```
>>> from random import shuffle
>>> shuffle(deck)
>>> pprint(deck[:12])
['3 of spades',
'2 of diamonds',
'5 of diamonds',
'6 of spades',
'8 of diamonds',
'1 of clubs',
'5 of hearts',
'Queen of diamonds',
'Queen of hearts',
'King of hearts',
'Jack of diamonds',
'Queen of clubs']
```

注意，我这里只打印了前 12 张牌，以节省空间。你可以自由地查看整个牌堆。

最后，为了让 Python 在你按下键盘上的 Enter 键时每次发一张牌，直到没有更多的牌，你只需创建一个小的 `while` 循环。假设你将创建牌堆所需的代码放入程序文件中，你可以在末尾添加以下内容：

```
while deck: input(deck.pop())
```

图 10-4 展示了可能的结果之一。注意，如果你在交互式解释器中尝试这个 `while` 循环，每次按下 Enter 键时都会打印出一个空字符串。（如果你想要中断这个序列，请按 Ctrl+D。）这是因为 `input` 返回你输入的内容（什么都没有），这将打印出来。在一个正常的程序中，这个 `input` 的返回值会被简单地忽略。为了在交互式环境中也“忽略”它，只需将 `input` 的结果赋值给一个你不会再看的变量，并给它起一个像 `ignore` 这样的名字。

![](img/118156_4_En_10_Fig4_HTML.png)

一个代码片段说明了从洗好的牌堆中获得的序列。

图 10-4

从洗好的牌堆中可能获得的序列之一



### shelve 和 json

在下一章中，你将学习如何在文件中存储数据，但如果你需要一个非常简单的存储解决方案，`shelve` 模块可以为你做大部分工作。你只需要提供给它一个文件名。在 `shelve` 中，唯一感兴趣的函数是 `open`。当调用（带文件名）时，它返回一个 `Shelf` 对象，你可以用它来存储东西。只需将其视为一个正常的字典（除了键必须是字符串之外），当你完成（并希望将东西保存到磁盘）时，调用它的 `close` 方法。

#### 一个潜在的陷阱

重要的是要意识到，`shelve.open` 返回的对象不是一个普通的映射，如下面的示例所示：

```
>>> import shelve
>>> s = shelve.open('test.dat')
>>> s['x'] = ['a', 'b', 'c']
>>> s['x'].append('d')
>>> s['x']
['a', 'b', 'c']
```

`'d'` 去哪里了？

解释很简单：当你在一个 `shelf` 对象中查找一个元素时，对象会从其存储版本中重建；当你将一个元素分配给一个键时，它会存储。在前面的示例中发生的情况如下：

*   列表 `['a', 'b', 'c']` 在键 `'x'` 下存储在 `s` 中。

*   存储表示被检索出来，从它构建了一个新的列表，并将 `'d'` 添加到副本中。这个修改后的版本 *没有被* 存储！

*   最后，再次检索原始内容——没有 `'d'`。

要正确修改使用 `shelve` 模块存储的对象，你必须将一个临时变量绑定到检索到的副本，然后在修改后再次存储副本.^(³⁵)

```
>>> temp = s['x']
>>> temp.append('d')
>>> s['x'] = temp
>>> s['x']
['a', 'b', 'c', 'd']
```

解决这个问题还有另一种方法：将 `open` 函数的 `writeback` 参数设置为 `true`。如果你这样做，你从或分配给 shelf 的所有数据结构都将保留在内存中（缓存），并且只有在关闭 shelf 时才写回磁盘。如果你不处理大量数据，并且不想担心这些事情，将 `writeback` 设置为 `true` 可能是个好主意。然后你必须确保在完成时关闭 shelf；一种方法是将 shelf 作为上下文管理器使用，就像打开文件一样，如下一章所述。

#### 一个简单的数据库示例

列表 10-8 展示了一个使用 `shelve` 模块的简单数据库应用程序。

```
