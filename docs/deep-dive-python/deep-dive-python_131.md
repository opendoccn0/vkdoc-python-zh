# 文件：celery/app/__init__.py
def shared_task(*args, **kwargs):
"""创建共享任务（装饰器）。
这可以由库作者使用，以创建适用于任何应用环境的任务。
返回：
~celery.local.Proxy：一个代理，它始终从当前应用的任务注册表中获取任务。
示例：
>>> from celery import Celery, shared_task
>>> @shared_task
... def add(x, y):
...     return x + y
...
>>> app1 = Celery(broker='amqp://')
>>> add.app is app1
True
>>> app2 = Celery(broker='redis://')
>>> add.app is app2
True
"""
def create_shared_task(**options):
def __inner(fun):
name = options.get('name')
