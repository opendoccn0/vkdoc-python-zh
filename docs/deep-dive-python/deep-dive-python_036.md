# 输出：(x, y=2, *, z=3)
for name, param in sig.parameters.items():
print(f"{name}: {param.kind}, default={param.default}")
