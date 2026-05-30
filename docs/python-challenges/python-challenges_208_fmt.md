# 递归下降：填充所有四个方向

`flood_fill(values2dim, x, y - 1)`

`flood_fill(values2dim, x + 1, y)`

`flood_fill(values2dim, x, y + 1)`

`flood_fill(values2dim, x - 1, y)`

## 验证

现在，我们以引言中定义的数组为起点，然后使用不同的起始位置执行泛洪填充。

```python
def create_world_and_expected_fills():
    first_world = [list(" # "),
                   list(" #"),
                   list("# #"),
                   list(" # # "),
                   list(" # ")]

    first_filled = [list("***# "),
                    list("****# "),
                    list("#***# "),
                    list(" #*# "),
                    list(" # ")]

    second_world = [list(" # # "),
                    list(" # #"),
                    list("# # # "),
                    list(" # # # "),
                    list(" # # ")]

    second_filled = [list(" #******#"),
                     list(" #******#"),
                     list("# #*****# "),
                     list(" # #*****# "),
                     list(" #*****# ")]

    return [(first_world, first_filled, 0, 0,),
            (second_world, second_filled, 4, 4)]

@pytest.mark.parametrize("world, expected, start_x, start_y",
                         create_world_and_expected_fills())
def test_flood_fill(world, expected, start_x, start_y):
    flood_fill(world, start_x, start_y)
    assert world == expected
```

## 解决方案 10b (★★✩✩✩)

扩展函数，使其能够填充作为矩形数组传递的任何图案。图案规范中不允许出现空格。

## 示例

以下是使用图案进行泛洪填充可能呈现的效果。该图案由多行字符组成：

```
.|.
-*-
.|.
```

如果从底部中心开始填充，将得到以下结果：

```
X .|..|.x
```