# 运行到第一个偶数或数组开头

```python
while right >= 0 and is_odd(numbers[right]):
    right -= 1

if left < right:
    swap(numbers, left, right)
    left += 1
    right -= 1
```

## 验证

要尝试它，请使用以下输入来展示其工作原理：

```python
>>> import numpy as np
>>> values = np.array([1, 2, 3, 4, 5, 6, 7])
... order_even_before_odd(values)
... print(values)
[2 4 6 1 5 3 7]

>>> values = np.array([1, 2, 3, 4, 5, 6, 7])
... order_even_before_odd_optimized(values)
... print(values)
[6 2 4 5 3 7 1]

>>> values = np.array([1, 2, 3, 4, 5, 6, 7])
... order_even_before_odd_optimized_v2(values)
... print(values)
[6 2 4 3 5 1 7]
```

## 6.3.2 解法 2：翻转 (★★✩✩✩)

编写通用函数，用于水平翻转二维数组（`flip_horizontally(values2dim)`）和垂直翻转二维数组（`flip_vertically(values2dim)`）。该数组应为矩形（即，没有一行比另一行长）。

### 示例

以下说明了此功能应如何工作：

| `flip_horizontally()` | `flip_vertically()` |
| :--- | :--- |
| 123 => 321 | 1144 => 3366 |
| 456 => 654 | 2255 => 2255 |
| 789 => 987 | 3366 => 1144 |

### 水平翻转算法

从数组的左侧和右侧向内遍历。为此，使用两个位置标记 `leftIdx` 和 `rightIdx`。在每一步，交换这些位置引用的值，并向内移动，直到位置重叠。终止条件为 `leftIdx >= rightIdx`。对所有行重复此过程。

以下序列展示了一行的描述操作，其中 `l` 代表 `leftIdx`，`r` 代表 `rightIdx`：

| 步骤 | 数组值 | 说明 |
| :--- | :--- | :--- |
| 1 | 1 2 3 4 | `l` 在左，`r` 在右 |
| 2 | 4 2 3 1 | 交换后，`l` 右移，`r` 左移 |
| 3 | 4 3 2 1 | 继续交换，直到 `l` 与 `r` 重叠 |

### 垂直翻转算法

从顶部和底部向中心移动，直到两个位置重叠。交换值，并对所有列重复此操作。该实现沿 x 方向遍历数组，并在垂直方向上使用两个位置标记。每次交换后，这些位置标记会相互靠近，直到它们交叉。然后继续处理下一个 x 位置。

该实现使用两个位置指针，并交换相应的值，直到位置指针交叉：

```python
def flip_horizontally(values2dim):
    max_y, max_x = get_dimension(values2dim)
    for y in range(max_y):
        left_idx = 0
        right_idx = max_x - 1
        while left_idx < right_idx:
            left_value = values2dim[y][left_idx]
            right_value = values2dim[y][right_idx]
```