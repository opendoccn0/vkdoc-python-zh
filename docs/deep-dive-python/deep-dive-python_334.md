# 用于同步线程的锁
lock = threading.Lock()
def withdraw(amount):
global balance
lock.acquire()  # (1) 获取锁
if balance >= amount:
new_balance = balance - amount
time.sleep(0.1)  # 模拟 I/O 操作
balance = new_balance
else:
raise Exception("余额不足")
lock.release()
thread1 = threading.Thread(target=withdraw, args=(500,))
thread2 = threading.Thread(target=withdraw, args=(700,))
thread1.start()
thread2.start()
thread1.join()
thread2.join()
print(f"最终账户余额：{balance}")
