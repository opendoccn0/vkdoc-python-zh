# 我们有一个阶梯函数
step = True
slopes = [
(
(None)
if (points[i] == points[i - 1])
else ((values[i] - values[i - 1]) / (points[i] - points[i - 1]))
)
for i in range(1, len(points))
]
