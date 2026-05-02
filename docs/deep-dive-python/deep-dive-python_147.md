# 文件：rq/decorators.py
from functools import wraps
from typing import TYPE_CHECKING, Any, Callable, Dict, List, Optional, Type, Union
class job:  # noqa
queue_class = Queue
def __init__(
self,
queue: Union['Queue', str],
connection: 'Redis',
timeout: Optional[int] = None,
result_ttl: int = DEFAULT_RESULT_TTL,
ttl: Optional[int] = None,
queue_class: Optional[Type['Queue']] = None,
...
):
"""一个装饰器，为装饰的函数添加一个 enqueue 方法，
该方法在调用时创建 RQ 作业。接受一个必需的 queue 参数，
可以是 Queue 类本身或表示队列名称的字符串。例如:: 
参数：
queue (Union['Queue', str]): 要使用的队列，可以是 Queue 类本身或队列名称（字符串）
connection (Optional[Redis], optional): Redis 连接。默认为 None。
timeout (Optional[int], optional): 作业超时。默认为 None。
result_ttl (int, optional): 结果生存时间。默认为 DEFAULT_RESULT_TTL。
ttl (Optional[int], optional): 生存时间。默认为 None。
...
"""
self.queue = queue
self.queue_class = backend_class(self, 'queue_class', override=queue_class)
self.connection = connection
self.timeout = timeout
self.result_ttl = result_ttl
self.ttl = ttl
...
def __call__(self, f):
@wraps(f)
def delay(*args, **kwargs):
if isinstance(self.queue, str):
queue = self.queue_class(name=self.queue, connection=self.connection)
else:
queue = self.queue
depends_on = kwargs.pop('depends_on', None)
job_id = kwargs.pop('job_id', None)
at_front = kwargs.pop('at_front', False)
if not depends_on:
depends_on = self.depends_on
if not at_front:
at_front = self.at_front
return queue.enqueue_call(
f,
args=args,
kwargs=kwargs,
timeout=self.timeout,
result_ttl=self.result_ttl,
ttl=self.ttl,
depends_on=depends_on,
job_id=job_id,
at_front=at_front,
...
)
f.delay = delay  # TODO: 在 3.0 中删除此行
f.enqueue = delay
return f
```

上面定义的`job`装饰器是一个基于类的装饰器，它为装饰的函数添加了一个 enqueue 方法。此方法在调用时创建一个 RQ 作业。装饰器接受几个参数来配置作业的行为，例如队列、连接、超时和 TTL（生存时间）。`__init__`方法使用提供的参数初始化装饰器，设置作业配置所需的必要属性。

`__call__`方法使类实例可调用。它包含实际的装饰逻辑。在片段中，`delay`函数是包装函数，它将`delay`和`enqueue`属性添加到装饰的函数中。

以下来自 RQ 库的测试用例展示了装饰器的使用示例：

```
class TestDecorator(RQTestCase):
def setUp(self):
super().setUp()
@job(queue='default', connection=self.connection)
def decorated_job(x, y):
return x + y
self.decorated_job = decorated_job
def test_decorator_preserves_functionality(self):
"""确保装饰的函数的功能仍然保留。”
self.assertEqual(self.decorated_job(1, 2), 3)
def test_decorator_adds_delay_attr(self):
"""确保装饰器为函数添加了 delay 属性，当调用时返回一个 Job 实例。”
self.assertTrue(hasattr(self.decorated_job, 'delay'))
job = self.decorated_job.enqueue(1, 2)
self.assertTrue(isinstance(job, Job))
def test_decorator_accepts_queue_name_as_argument(self):
"""确保将队列名称传递给装饰器将作业放入正确的队列。”
@job(queue='queue_name', connection=self.connection)
def hello():
return 'Hi'
result = hello.enqueue()
self.assertEqual(result.origin, 'queue_name')
```

装饰器为装饰的函数添加了`enqueue`属性，并且使用`function_name.enqueue()`调用将作业添加到队列中。



## 支持异步的装饰器

到目前为止，我们已经介绍了支持同步装饰函数的装饰器示例。在利用 asyncio 模式的函数的情况下，需要使用 `await function_name()` 语法来调用装饰函数。

下面定义的 `function_wrapper` 装饰器（在 *gradio* 库中定义）智能地支持同步和异步范式：

```
