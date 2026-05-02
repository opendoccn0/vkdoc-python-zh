# **收集小于等于 / 大于枢轴的元素**

pivot = values[0]

below_or_equals = [value **for** value **in** values[1:] **if** value <= pivot]

aboves = [value **for** value **in** values[1:] **if** value > pivot]

