# 文件：IPython/core/history.py
class HistoryManager(HistoryAccessor):
"""一个类，用于将所有与历史相关的功能组织在一个地方。"""
save_thread = Instance("IPython.core.history.HistorySavingThread", allow_none=True)
...
def __init__(self, shell=None, config=None, **traits):
Create a new history manager associated with a shell instance."""
...
self.save_flag = threading.Event()  # (1)
self.db_input_cache_lock = threading.Lock()
...
if self.enabled and self.hist_file != ":memory:":
self.save_thread = HistorySavingThread(self)
self.save_thread.start()
def store_output(self, line_num):
"""如果启用了数据库输出日志记录，则将指示提示号的所有输出保存到数据库。它在代码执行后由 run_cell 调用。
参数

line_num : int
从该行号开始保存输出
"""
if (not self.db_log_output) or (line_num not in self.output_hist_reprs):
return
output = self.output_hist_reprs[line_num]
with self.db_output_cache_lock:
self.db_output_cache.append((line_num, output))
if self.db_cache_size <= 1: # (2)
self.save_flag.set()
class HistorySavingThread(threading.Thread):
"""这个线程负责将历史写入数据库，以便在写入过程中不会阻塞 UI。
它等待 HistoryManager 的 save_flag 被设置，然后写入历史缓存。主线程负责在缓存大小达到定义的阈值时设置标志。”
daemon = True
stop_now = False
enabled = True
def __init__(self, history_manager):
super(HistorySavingThread, self).__init__(name="IPythonHistorySavingThread")
self.history_manager = history_manager
@only_when_enabled
def run(self):
atexit.register(self.stop)
