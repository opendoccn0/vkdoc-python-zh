# 最后再处理

`waiting_persons.enqueue("Michael again")`

`next_person = waiting_persons.dequeue()`

`print("Processing " + next_person)`

这个小示例程序应产生以下输出：

```
Processing Marcello
Processing Michael
Processing Karthi
Processing Michael again
```

**算法** 你已经了解到栈适合反转列表的顺序。假设你恰当地组合两个栈，一个作为输入缓冲区，一个作为输出缓冲区。在这种情况下，你可以很容易地实现一个队列，如下所示。唯一有点棘手的是，当输出缓冲区为空时，你只需将数据从输入缓冲区转移到输出缓冲区。

```python
class Queue:
    def __init__(self):
        self._inbox = Stack()
        self._outbox = Stack()

    def enqueue(self, elem):
        self._inbox.push(elem)

    def dequeue(self):
        if self.is_empty():
            raise QueueIsEmptyException()
        self._transfer_inbox_to_outbox()
        return self._outbox.pop()

    def peek(self):
        if self.is_empty():
            raise QueueIsEmptyException()
        self.__transfer_inbox_to_outbox()
        return self._outbox.peek()

    def is_empty(self):
        return self._inbox.is_empty() and self._outbox.is_empty()

    def _transfer_inbox_to_outbox(self):
        if self._outbox.is_empty():
```