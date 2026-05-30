# 进一步向右移动！

`pos_x += 1`

`steps += 1`

**返回** `results`

在完整遍历完一层后，你需要将位置指针向中心移动一个位置。这一点很容易被遗忘。

所展示的算法是可行的，但它需要相当多的特殊处理。

## 优化后的算法

再次观察图形，然后思考一下。你知道，最初整个数组都是一个有效的移动区域。在每次迭代中，处理完外层后，你会继续向内移动。现在，你可以像之前一样，通过四个位置标记来指定有效范围。不过，在更新时，你可以采用更巧妙的方式。

你会注意到，向右移动后，顶行被处理完毕，因此你可以将计数器 `min_y` 增加 1。如果向下移动，则最右侧被遍历，计数器 `max_x` 减少 1。向左移动时，底行被处理，计数器 `max_y` 减少 1。最后，向上移动时，计数器 `min_x` 增加 1。为了检测何时需要递增，你可以实现一个工具函数 `is_outside()` 或进行范围检查。

此外，你仍然可以利用按螺旋遍历顺序定义方向常量的优势，然后在枚举中实现一个 `next()` 函数，该函数指定每种情况下的后续方向。同样，你可以在那里将偏移量 `dx` 和 `dy` 定义为一个元组。

```python
class Direction(Enum):
    RIGHT = (1, 0)
    DOWN = (0, 1)
    LEFT = (-1, 0)
    UP = (0, -1)

    def next(self):
        keys = list(Direction.__members__.keys())
        pos = keys.index(self.name)
        return list(Direction)[(pos + 1) % len(keys)]
```

有了这些思考和准备工作，你现在就可以以一种可读且易于理解的方式实现螺旋遍历，如下所示：

```python
def spiral_traversal_optimized(values2dim):
    pos_x = 0
    pos_y = 0
    min_x = 0
    min_y = 0
    max_y, max_x = get_dimension(values2dim)
    results = []
    dir = Direction.RIGHT
    steps = 0
    all_steps = max_y * max_x

    while steps < all_steps:
```