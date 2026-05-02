# 为无主模式实例化密钥对象
if not opts.get("eauth"):
self.key = self.key(opts)
self.auth = None
...
def _get_args_kwargs(self, fun, args=None):
argspec = salt.utils.args.get_function_argspec(fun)
if args is None:
args = []
if argspec.args:
