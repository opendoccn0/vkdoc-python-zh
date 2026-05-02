# 重新排到末尾

waiting_persons.enqueue("Michael again")

next_person = waiting_persons.dequeue()

**print**("Processing " + next_person)

这个小示例程序会输出以下内容：

Processing Marcello

Processing Michael

Processing Karthi

Processing Michael again

**第 5 章 基本数据结构：列表、集合和字典** **注意：是否需要自定义创建栈和队列？**

让我们回顾一下：使用栈时，你得到的是最后存储的元素作为第一个元素（即逆插入顺序）。这就是为什么它被称为***后进先出***（***LIFO***）。如你所知，在概念上，插入时使用一个名为 `push()` 的函数，移除时使用一个名为 `pop()` 的函数。另一方面，队列代表了我们从购物或售票机中熟知的排队。在这里，先到的人先走。因此，我们称之为***先进先出***（***FIFO***）。通常，相应的操作被称为 `enqueue()` 和 `dequeue()`。

**轻松地用列表模拟栈和队列** 如前所述，Python 默认既不提供栈也不提供队列作为数据结构，但确实提供了功能强大的列表。

使用它们，可以轻松实现前面提到的栈和队列的功能。

在这两种情况下，你都使用函数 `append()` 来添加元素，例如模拟 `push()` 或 `enqueue()`。此外，列表提供了函数 `pop()`。它可以选择性地传入一个索引，该索引决定了要移除元素的位置——不带索引时，则简单地移除最后一个元素。让我们看看如何用列表模拟栈和队列：

