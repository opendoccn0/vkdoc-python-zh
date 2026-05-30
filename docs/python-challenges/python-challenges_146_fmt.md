# 闭合三角形

`values_with_loop.append(values[0])`

`side1 = values_with_loop[0:3]`

`side2 = values_with_loop[2:5]`

`side3 = values_with_loop[4:7]`

或者，创建三个切片，并在第三个切片中添加第 0 个元素以使其匹配：`side1 = values[0:3]`

`side2 = values[2:5]`

`side3 = values[4:6]`