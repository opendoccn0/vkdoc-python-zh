# **递归下降**

**return** pascal_rec(row - 1, col) + pascal_rec(row - 1, col - 1)

**使用 functools 模块的 lru_cache 进行内置记忆化**

你之前已经见过使用装饰器进行包装。通过使用 functools 模块中的 LRU 缓存（最近最少使用），整个实现可以写得更优雅、更简短。此外，不再有错误调用的危险，因为记忆化功能并非由你自己实现。

第 7 章 高级递归

**斐波那契数列的 LRU 缓存** 像往常一样，我们以斐波那契数列的计算为例。它们也在 functools 模块的文档中被使用

[在线 (https://docs.python.org/3/library/functools.html](https://docs.python.org/3/library/functools.html))，此处做了最小程度的改编。

通过用 @lru_cache 标记一个函数，可以激活对先前计算结果的缓存。这里可以通过参数 maxsize 来限制数量。默认值为 128。指定 None 会使大小不受限制，但也会禁用 LRU 功能。

>>> @functools.lru_cache(maxsize=None)

... @check_argument_is_positive_integer

... **def** fib_rec(n):

... **if** n == 1 **or** n == 2:

... **return** 1

...

... **return** fib_rec(n-1) + fib_rec(n-2)

让我们尝试一些操作。使用 cache_info() 可以输出关于缓存的信息。这是在调用函数之前和计算之后完成的。

>>> fib.cache_info()

CacheInfo(hits=0, misses=0, maxsize=None, currsize=0)

>>> [fib(n) **for** n **in** range(1, 19)]

[1, 1, 2, 3, 5, 8, 13, 21, 34, 55, 89, 144, 233, 377, 610, 987, 1597, 2584]

>>> fib.cache_info()

CacheInfo(hits=32, misses=18, maxsize=None, currsize=18)

**帕斯卡三角形的 LRU 缓存** 记忆化也可以非常容易地添加到帕斯卡三角形的计算中，如下所示：

@functools.lru_cache(maxsize=None)

**def** pascal_rec(row, col):

