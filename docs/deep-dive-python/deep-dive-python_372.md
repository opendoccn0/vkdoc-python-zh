# 文件：dir/init_1.py
import pickle
class MyClass:
def __init__(self, value):
self.value = value
print("Initialized with value:", value)
obj = MyClass(10)
