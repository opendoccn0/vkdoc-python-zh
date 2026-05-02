# 调用原始 type.__new__ 来创建类
return super().__new__(cls, name, bases, attrs)
class MyClass(metaclass=LoggingMeta):
def __init__(self, value):
self.value = value
def display(self):
self.log(f"Displaying value: {self.value}")
