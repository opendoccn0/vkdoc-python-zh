# 文件：pyomo/core/base/piecewise.py
def _characterize_function(name, tol, f_rule, model, points, *index):
"""
生成一系列范围值并检查凸性/凹性。假设域点按递增顺序排序。
"""
points = [value(_p) for _p in points]
...
values = [value(_p) for _p in values]
step = False
try:
slopes = [
(values[i] - values[i - 1]) / (points[i] - points[i - 1])
for i in range(1, len(points))
]
except ZeroDivisionError:
