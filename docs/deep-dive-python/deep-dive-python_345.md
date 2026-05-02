# 创建一个共享整数，初始值 0
counter = Value('i', 0)
def increment(shared_counter):
with shared_counter.get_lock():    # 获取锁以安全更新
shared_counter.value += 1
if __name__ == "__main__":
