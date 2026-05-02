# **将辅助柱上的圆盘数量减一后移动到目标柱**

move_tower(n - 1, helper, source, destination)

为了减少细节展示，建议使用以下函数的定义：

**def** solve_tower_of_hanoi(n):

**print**("Tower Of Hanoi", n)

move_tower(n, 'A', 'B', 'C')

要解决问题，必须使用所需的圆盘数量调用该函数，如下所示：

>>> solve_tower_of_hanoi(3)

Tower Of Hanoi 3

A -> C

A -> B

C -> B

A -> C

B -> A

B -> C

A -> C

第 7 章 高级递归

**提示：将递归作为一种工具**

尽管这个问题乍听起来相当棘手，但用递归可以很容易地解决。

这个任务再次表明，递归通过将问题分解成几个不那么难解决的较小子问题，有助于降低难度。

**附加题：创建基于控制台的图形化格式**

对于两个圆盘，效果大致如下：

Tower Of Hanoi 2

A B C

| | |

#|# | |

##|## | |

------- ------- -------

移动圆盘：1 : 柱 [A] -> 柱 [B]

A B C

| | |

| | |

##|## #|# |

------- ------- -------

移动圆盘：2 : 柱 [A] -> 柱 [C]

A B C

| | |

| | |

| #|# ##|##

------- ------- -------

移动圆盘：1 : 柱 [B] -> 柱 [C]

A B C

| | |

| | #|#

| | ##|##

------- ------- -------

第 7 章 高级递归

首先，我们来看看图形输出算法是如何变化的。寻找解决方案的部分完全保持不变。你只需在实现中添加 `Tower` 类，并在求解时传入一个以 lambda 表达式形式表示的动作。

你需要修改函数 `solve_tower_of_hanoi(n)`，在其中创建三个 `Tower` 对象，并将所需数量的圆盘放置在输出柱上。

**def** solve_tower_of_hanoi_v2(n):

**print**("Tower Of Hanoi", n)

source = Tower("A")

helper = Tower("B")

destination = Tower("C")

