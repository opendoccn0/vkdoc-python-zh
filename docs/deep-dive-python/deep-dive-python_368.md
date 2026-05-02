# 文件：dir/pickling_example_1.py
import pickle
class MyClass:
attr = "class attribute"
def __init__(self, value):
self.value = value
obj = MyClass(10)
