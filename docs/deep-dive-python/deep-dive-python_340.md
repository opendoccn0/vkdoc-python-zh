# 从我们的#job 信号量中检索槽位并构建
with _job_semaphore:
self._compile(obj, src, ext, cc_args, extra_postargs, pp_opts)
finally:
