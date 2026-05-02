# 一个演示上下文管理器
class SimpleContextManager:
    def __init__(self, name):
        self.name = name
    def __enter__(self):
        print(f"Entering context: {self.name}")
        return self
    def __exit__(self, exc_type, exc_value, traceback):
        print(f"Exiting context: {self.name}")
