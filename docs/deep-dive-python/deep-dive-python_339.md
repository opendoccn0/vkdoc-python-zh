# 设置信号量以防止在扩展级别并行化时超过编译作业数（python >= 3.5）
with _global_lock:
if _job_semaphore is None:
_job_semaphore = threading.Semaphore(jobs)
...
def single_compile(args):
obj, (src, ext) = args
...
try:
