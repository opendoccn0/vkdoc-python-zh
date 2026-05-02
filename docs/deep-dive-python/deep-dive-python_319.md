# 以相反的顺序迭代，以确保我们得到正确位置参数的默认值。
for arg, default in itertools.zip_longest(
reversed(argspec.args), reversed(argspec.defaults or ())
):
args.append(self.opts.get(arg, default))
